---
name: transaction-simulation-check
description: "Verify transaction effects by simulation before signing."
---

# Transaction Simulation Check

Verify transaction effects by simulation before signing.


## Workflow

1. Simulate against live state or a fork executing real precompiles.
2. Compare simulated balance and allowance changes with the approval text.
3. Check unlimited approvals and residual balances that can actually be taken.

## Falsifiers

- Measure residual value on the in-scope chain before scoring impact.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
