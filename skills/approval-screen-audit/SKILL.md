---
name: approval-screen-audit
description: "Check that an approval screen shows exactly what gets signed."
---

# Approval Screen Audit

Check that an approval screen shows exactly what gets signed.


## Workflow

1. Compare displayed origin, recipient, amount, fee, chain, and memo against the signed payload.
2. Flag raw encoded payloads with only a hostname label as blind signing.
3. Contrast with the wallet's own simulation or explainer screen when one exists.

## Falsifiers

- A hardware device showing signed values limits impact to display error.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
