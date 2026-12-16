---
name: iframe-permission-matrix
description: "Test whether embedded frames inherit top-level dApp permission."
---

# Iframe Permission Matrix

Test whether embedded frames inherit top-level dApp permission.


## Workflow

1. Embed a cross-origin frame in a connected dApp; check silent address exposure and signing popup labels.
2. Reverse the test: connected dApp embedded in an attacker page.
3. Verify signatures cryptographically and keep negative controls.

## Falsifiers

- Events proven but responses not proven means claim exactly that half.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
