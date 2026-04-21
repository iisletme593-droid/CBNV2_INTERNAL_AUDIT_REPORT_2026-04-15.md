# CBNV2 Internal Security Review

- Date: 2026-04-15
- Reviewer: Internal automated + manual review
- Scope:
  - Token contract: `CBNV2` at `TGuiaNC6CA7eq2vFE1sF6qc9JmYkyDd6qR`
  - Vesting contracts:
    - Team: `TWRcxJbmG9UKabqg9gjYKE7WhcDsMFhWGV`
    - Marketing: `TDX886mFsEcBuwRkREKpm1NaiBVzM7ydUU`
- Sources reviewed:
  - `contracts/CBNV2.sol`
  - `contracts/CBNV2Vesting.sol`
  - On-chain deployment + funding transactions

## Method

1. ABI-level function surface review (mutative and privileged functions).
2. Manual logic review of minting, transfer, and vesting release flow.
3. On-chain state checks:
   - total supply and treasury balance
   - vesting balances and releasable amounts
4. Verification status check via TRONSCAN API (`verify_status`).

## Contract Surface Summary

### CBNV2

- Exposed mutative functions: `transfer`, `transferFrom`, `approve`
- No privileged admin methods detected:
  - no `mint`
  - no `pause/unpause`
  - no blacklist/whitelist
  - no owner-only parameter update
- Supply model: fixed supply minted once in constructor to treasury.

### CBNV2Vesting

- Constructor sets immutable fields: token, beneficiary, start, cliff, duration.
- Release model: linear vesting with cliff.
- `release()` updates `released` before transfer and emits `Released`.
- No admin override function to drain vesting contract.

## Findings

### Critical

- None identified in scoped contracts.

### High

- None identified in scoped contracts.

### Medium

- Centralization risk:
  - Treasury and both vesting beneficiaries are currently the same EOA (`TRKiVNAR...`).
  - Operational risk is concentrated in one key holder.

### Low

- Operational gas risk:
  - Deployer wallet TRX balance is low after deployment/vesting operations.
  - Future on-chain admin operations may fail without additional TRX.

## On-chain Evidence

- Token deploy tx:
  - `bc1187408ed124b49b1ccfc49c468baa70d056e2ef3c7f3a9fe5c27b282585ee`
- Team vesting deploy tx:
  - `e1a7064ee862b6ae2f4666c35b00e373c7348c6531d0aed8cf4071875feeef63`
- Team vesting funding tx:
  - `c990a51af54da5f8ec60cb709d130afc88376fef9ef050fa810ac285b2bdbec8`
- Marketing vesting deploy tx:
  - `c06a4196a05adb66c06672d5d28189ac00bf94dc69bea0184f2ba7f121335c4e`
- Marketing vesting funding tx:
  - `76889e3f8b9882953b4d7be3e662cb54772bc3b01df3dafc12e789976182d907`

## Current State (Snapshot)

- Token verified on TRONSCAN: yes (`verify_status=2`)
- Treasury balance: `920,000,000 CBNV2`
- Team vesting balance: `50,000,000 CBNV2`
- Marketing vesting balance: `30,000,000 CBNV2`
- Releasable now: `0` (cliff active)

## Recommendations

1. Move treasury authority to multi-signature control for key-risk reduction.
2. Keep deploy/ops wallet funded with maintenance TRX before any new on-chain action.
3. Publish third-party independent audit for external trust signaling.

## Disclaimer

This is an internal technical review and is **not** an independent third-party certified audit.
