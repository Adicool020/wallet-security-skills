# wallet-security-skills

Wallet and signing security skills: origin binding, approval screens, sighash, and phishing defense. Authorized testing with disposable test wallets only.

## Skills

| Skill | What it covers |
|---|---|
| [origin-binding-audit](skills/origin-binding-audit/SKILL.md) | Audit how a wallet extension derives and binds dApp origin. |
| [approval-screen-audit](skills/approval-screen-audit/SKILL.md) | Check that an approval screen shows exactly what gets signed. |
| [sighash-audit](skills/sighash-audit/SKILL.md) | Audit Bitcoin sighash handling in PSBT signing flows. |
| [iframe-permission-matrix](skills/iframe-permission-matrix/SKILL.md) | Test whether embedded frames inherit top-level dApp permission. |
| [seed-safety](skills/seed-safety/SKILL.md) | Hard rules for seed phrases, private keys, and credentials. |
| [transaction-simulation-check](skills/transaction-simulation-check/SKILL.md) | Verify transaction effects by simulation before signing. |
| [anti-phishing-guard](skills/anti-phishing-guard/SKILL.md) | Anti-phishing checks before clicking, registering, claiming, installing, or connecting a wallet. |
| [wallet-signing-handoff](skills/wallet-signing-handoff/SKILL.md) | Hand a prepared signing step to the wallet owner for one tap. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Authorized testing only. Stay inside program scope, use disposable test accounts and wallets, and never touch real user data or funds.

## License

MIT. See [LICENSE](LICENSE).
