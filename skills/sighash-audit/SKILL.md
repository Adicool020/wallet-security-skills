---
name: sighash-audit
description: "Audit Bitcoin sighash handling in PSBT signing flows."
---

# Sighash Audit

Audit Bitcoin sighash handling in PSBT signing flows.


## Workflow

1. Trace whether sighash comes from the PSBT, a dApp parameter, or a wallet default.
2. Test non-committing types (NONE, SINGLE without matching output, ANYONECANPAY) for rejection or warning.
3. Prove with cryptographic verification and a SIGHASH_ALL control; state synthetic-UTXO caveats.

## Falsifiers

- A sighash producing an invalid on-chain signature is correctness, not theft.

## Boundaries

- Authorized testing only, inside program scope and rules.
- Disposable test accounts and wallets; never real user data or funds.
- A lead is not a finding until proven live with a control case.
