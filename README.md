# sBTC Staking-as-a-Service — README

**Contract**: `sBTC Staking-as-a-Service`
**Purpose**: Allow users to stake sBTC tokens for time-locked periods and earn rewards. Rewards scale with a base APR and receive additional bonus based on lock duration.

---

## Table of contents

- [sBTC Staking-as-a-Service — README](#sbtc-staking-as-a-service--readme)
  - [Table of contents](#table-of-contents)
  - [System overview](#system-overview)
  - [Key features](#key-features)
  - [Contract architecture](#contract-architecture)
  - [Data model and maps](#data-model-and-maps)
    - [`staker-positions` map (keyed by staker principal)](#staker-positions-map-keyed-by-staker-principal)
    - [`staking-stats` map (keyed by staker principal)](#staking-stats-map-keyed-by-staker-principal)
  - [Rewards calculation](#rewards-calculation)
  - [Public API (functions)](#public-api-functions)
    - [Read-only](#read-only)
    - [Transactional (public)](#transactional-public)
  - [Admin API](#admin-api)
  - [Usage examples](#usage-examples)
    - [Example: stake 0.01 sBTC for 3 months](#example-stake-001-sbtc-for-3-months)
    - [Example: claim rewards](#example-claim-rewards)
    - [Example: unstake after lock](#example-unstake-after-lock)
  - [Security considerations \& known issues](#security-considerations--known-issues)
  - [Testing and deployment notes](#testing-and-deployment-notes)
  - [Suggestions \& improvements (roadmap)](#suggestions--improvements-roadmap)
  - [Quick reference — errors \& constants](#quick-reference--errors--constants)

---

## System overview

This contract lets users deposit (stake) sBTC tokens and earn rewards calculated from:

- A **base APR** (stored in `rewards-rate`, default 5% represented as `u500` scaled by 100),
- A **lock-period bonus** that increases reward proportionally with longer lock periods.

Stake positions are time-locked for a configurable `lock-period` (minimum 1 month ≈ 2628 blocks). Users may only have one active stake (current implementation). Rewards are claimed separately, and users can unstake once their lock period has elapsed — unstaking claims remaining rewards automatically and returns the staked sBTC.

---

## Key features

- Minimum stake amount: **0.001 sBTC** (stored as `minimum-stake-amount` = `u100000`, using 8 decimals).
- Base reward rate: **5% APR** (default).
- Minimum lock period: **1 month** (`u2628` blocks).
- Reward multiplier increases with lock duration.
- Single-position per staker (current design).
- Admin can update `rewards-rate` and the configured sBTC token principal (owner-only).

---

## Contract architecture

High-level components:

- **Trait**: `sbtc-token-trait` — expected sBTC interface with `transfer` and `get-balance`.
- **Globals / constants**: minimums, owner, block counts, error constants.
- **Vars**:

  - `total-staked` — total sBTC staked by all stakers
  - `total-rewards` — total rewards issued by contract
  - `last-reward-block` — reserved (present but not actively used in the current reward flow)
  - `sbtc-token` — principal of the sBTC token contract used for transfers
  - `rewards-rate` — base APR (scaled)
- **Maps**:

  - `staker-positions` — per-principal stake data (amount, start-block, lock-period, rewards-claimed, last-claim-block)
  - `staking-stats` — per-principal aggregated stats (total-staked, total-rewards-claimed, stake-count)
- **Public entrypoints**:

  - `stake-tokens` — create a stake (transfers sBTC into this contract)
  - `claim-rewards` — calculate & transfer rewards to staker
  - `unstake` — requires lock expiry; claims rewards and returns staked sBTC
  - `update-rewards-rate` & `update-sbtc-token` — admin operations

---

## Data model and maps

### `staker-positions` map (keyed by staker principal)

Fields:

- `amount: uint` — amount staked
- `start-block: uint` — block when stake started
- `lock-period: uint` — lock duration in blocks
- `rewards-claimed: uint` — cumulative rewards claimed by this stake
- `last-claim-block: uint` — block at which rewards were last claimed

### `staking-stats` map (keyed by staker principal)

Fields:

- `total-staked: uint` — cumulative amount staked by that principal (across the single-position model)
- `total-rewards-claimed: uint` — cumulative rewards claimed
- `stake-count: uint` — number of stakes performed (currently increments per stake attempt)

---

## Rewards calculation

`calculate-rewards(staker)` computes rewards as follows:

1. `current-block = stacks-block-height`
2. `blocks-staked = current-block - last-claim-block` (rewards are only for the period since last claim)
3. `base-reward = stake-amount * rewards-rate * (blocks-staked / blocks-per-year)`
4. `lock-bonus = (lock-period / blocks-per-year)` (this is a multiplicative factor)
5. `bonus-reward = base-reward * lock-bonus`
6. `total = base-reward + bonus-reward`

Notes:

- In Clarity integer arithmetic truncates fractional parts. Consider this in precision sensitive calculations.
- `rewards-rate` is stored scaled by 100 in the present contract (e.g., `u500` corresponds to 5% APR). Confirm scaling expectations before changing values.

---

## Public API (functions)

### Read-only

- `get-staker-position (staker principal) -> (optional (tuple ...))`
- `get-staking-stats (staker principal) -> (optional (tuple ...))`
- `get-total-staked () -> uint`
- `calculate-rewards (staker principal) -> (response uint uint)` — returns the computed, unclaimed rewards for `staker`.

### Transactional (public)

- `stake-tokens (sbtc-contract <sbtc-token-trait>) (amount uint) (lock-period uint)`

  - Validations:

    - `sbtc-contract` must match the configured `sbtc-token` principal.
    - `amount > minimum-stake-amount`.
    - staker must have no existing stake (single-position).
    - `lock-period >= 2628` (1 month).
  - Behavior:

    - Transfers `amount` of sBTC from `staker` to contract.
    - Creates `staker-positions` entry and updates `staking-stats` and `total-staked`.

- `claim-rewards (sbtc-contract <sbtc-token-trait>)`

  - Validations:

    - `sbtc-contract` must match configured token.
    - Must have rewards > 0.
  - Behavior:

    - Calculates rewards and performs a transfer from contract to `staker`.
    - Updates `rewards-claimed`, `last-claim-block`, `staking-stats`, `total-rewards`.

- `unstake (sbtc-contract <sbtc-token-trait>)`

  - Validations:

    - `sbtc-contract` must match configured token.
    - Current block >= `start-block + lock-period`.
  - Behavior:

    - Calls `claim-rewards` internally.
    - Transfers staked amount back to `staker`.
    - Deletes `staker-positions` and decrements `total-staked`.

---

## Admin API

- `update-rewards-rate (new-rate uint)`: Owner-only. Sets `rewards-rate`. Validates `< u10000` (max 100% APR in current scaling).
- `update-sbtc-token (new-token principal)`: Owner-only. Intended to update configured sBTC token principal.

**Important implementation note**: The present `update-sbtc-token` calls `is-valid-sbtc-contract(new-token)` which checks equality against the current `sbtc-token` — this will always fail unless the new token equals the currently stored token. In other words, as written, `update-sbtc-token` cannot change the token principal. See **Known issues & suggestions** below.

---

## Usage examples

> These are conceptual examples. In the wallet/CLI you will call the contract principal and function with appropriate args and post conditions.

### Example: stake 0.01 sBTC for 3 months

- Call `stake-tokens` with:

  - `sbtc-contract`: principal equal to configured sBTC token (the contract's `sbtc-token`)
  - `amount`: `u1000000` (0.01 sBTC with 8 decimals)
  - `lock-period`: `u7884` (≈ 3 months if 2628 blocks per month)

### Example: claim rewards

- Call `claim-rewards` with `sbtc-contract = configured principal`.
- The contract calculates rewards from `last-claim-block` to current block and transfers rewards to caller.

### Example: unstake after lock

- Call `unstake` with `sbtc-contract = configured principal`.
- Valid only after `start-block + lock-period` <= `stacks-block-height`.

---

## Security considerations & known issues

As a senior reviewer, I highlight the following important items you should address before production use:

1. **Token validation bug**

   - `is-valid-sbtc-contract` checks equality with the stored `sbtc-token`. This makes `update-sbtc-token` unusable because the new token will rarely equal the old one. Replace `is-valid-sbtc-contract` (or its use in `update-sbtc-token`) with an appropriate trait check or remove the incorrect equality requirement. Example: remove the `is-valid-sbtc-contract` check from `update-sbtc-token` or implement a trait conformance test (Clarity can’t introspect trait conformance at runtime; rely on owner governance and careful deployment).

2. **Single-position limitation**

   - The contract prevents multiple concurrent stakes per staker (`err-already-staked`). If users require multiple stakes, consider supporting multiple positions per principal (e.g., list-map or incremental position IDs).

3. **Reward funding and token supply**

   - The contract transfers rewards from the contract itself using the same `sbtc-token` contract. Make sure the contract account has a balance of sBTC reserved for rewards, or integrate a rewards-minting mechanism (if token supports minting). Without pre-funded reward balance, `transfer` will fail.

4. **Integer truncation and precision**

   - Clarity integer math truncates divisions. Reward calculations use integer division (e.g., `(/ blocks-staked blocks-per-year)`), which may truncate small rewards to zero for small `blocks-staked` values. Consider increasing precision (scale intermediate multipliers) to prevent premature zeroing.

5. **Unchecked `last-reward-block`**

   - `last-reward-block` exists but is unused in the reward flow. Either remove or use for global reward accrual bookkeeping.

6. **`try!` usage & error messages**

   - The code uses `try!` for token transfers. Ensure token's `transfer` response types and parameter ordering match the trait. If the token contract uses different parameter order/arg types, transfers will fail.

7. **Reentrancy & composability**

   - Clarity is deterministic and lacks classical EVM-style reentrancy, but always ensure careful ordering: state updates should occur before external calls when appropriate, or vice versa with clear reasoning. In this contract, transfers are performed before storing the position on `stake-tokens` — which is acceptable only if the external call returns success; currently `try!` will abort on non-ok, so it's safe.

8. **Access control**

   - Admin operations are guarded by `contract-owner = tx-sender` at deployment. Remember that `contract-owner` is a constant set at contract deploy time from `tx-sender`. If owner recovery or multisig is needed, implement explicit multisig or governance.

9. **Overflows / underflows**

   - Clarity uses safe unsigned math; but check for possible underflow in `var-set total-staked (- (var-get total-staked) (get amount position))` on `unstake`. The amount being subtracted should always be ≤ `total-staked` if logic is correct — validate in tests.

---

## Testing and deployment notes

- **Local testing**: Use Clarinet or other local Clarity tooling to run unit tests and integration flows:

  - Test staking lifecycle: stake → claim → unstake (after lock).
  - Test edge cases: claim with zero rewards, stake with insufficient amount, stake existing position, update rewards as non-owner.
  - Test token transfer failures (simulate token rejecting transfer).
- **Manual checks**:

  - Ensure the contract account has sBTC tokens to pay out rewards.
  - Simulate rewards accrual over small block windows and confirm integer truncation behavior is acceptable.
- **Deployment**:

  - When deploying on mainnet/testnet, set `sbtc-token` to the canonical sBTC principal.
  - Confirm `contract-owner` is the intended owner (set at deployment time by tx-sender).
- **Monitoring**:

  - Monitor `total-staked`, `total-rewards`, and per-staker maps for correctness.
  - Add event logging if desired (Clarity logs), or maintain off-chain indexer to track activity.

---

## Suggestions & improvements (roadmap)

- Support multiple simultaneous stakes per principal (position IDs).
- Add partial unstake capability and proportional reward handling.
- Improve reward precision: use scaling factor (e.g., 1e6) for intermediate calculations to avoid truncation loss.
- Add emergency withdraw or pausable functionality for admin in case of security incidents.
- Introduce an external reward-funding mechanism: periodic funded reward pool or reward streaming from a treasury contract.
- Replace `is-valid-sbtc-contract` equality check with a configurable `trusted-token` flag and an oracle/trusted-deployer process, or remove it altogether and rely on admin/operator verification.
- Add on-chain events (logs) for `StakeCreated`, `RewardsClaimed`, `Unstaked`, and `AdminUpdate` to make indexing and monitoring easier.
- Add unit tests that simulate token behavior variations.

---

## Quick reference — errors & constants

- `minimum-stake-amount = u100000` (0.001 sBTC, 8 decimals)
- `blocks-per-year = u52560` (approx)
- `rewards-rate = u500` (5% APR scaled by 100)
- Error constants:

  - `err-owner-only (err u100)`
  - `err-already-staked (err u101)`
  - `err-no-stake-found (err u102)`
  - `err-insufficient-balance (err u103)`
  - `err-minimum-stake (err u104)`
  - `err-lock-period (err u105)`
  - `err-invalid-amount (err u106)`
  - `err-invalid-contract (err u107)`
