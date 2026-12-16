---
name: wallet-signing-handoff
description: "Hand a prepared signing step to the wallet owner for one tap."
---

# Wallet Signing Handoff

Hand a prepared signing step to the wallet owner for one tap.


## Workflow

1. Prepare payload, fields, and expected approval text before the handoff.
2. Verify the link opens as a page in the wallet browser, not a download.
3. Verify completion at the source: connected account, balance or points change, transaction on chain.

## Falsifiers

- Login or approval alone is not completion.
- Never sign, connect, or submit as the owner.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
