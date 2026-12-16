---
name: origin-binding-audit
description: "Audit how a wallet extension derives and binds dApp origin."
---

# Origin Binding Audit

Audit how a wallet extension derives and binds dApp origin.


## Workflow

1. Map the hop chain: inpage, content relay, background, approval UI, signer, response routing.
2. Classify origin derivation: page-supplied, tab-origin ignoring frame, hostname-only, exact frame origin, response routed without document binding.
3. Run the origin matrix with controls: approved origin, same-host other port/scheme, localhost twin, cross-origin and same-host iframes, after revoke, navigate-before-approve.

## Falsifiers

- Clean code does not cancel the live matrix; the matrix decides.
- Hostname-only authorization leaks across ports and schemes.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
