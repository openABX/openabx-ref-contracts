# OpenABX Reference Contracts

**Clean-room Ralph implementation of the ABD stablecoin protocol on Alephium.**

Testnet-only. **Not deployed to mainnet.** The live ABD protocol on mainnet is operated by AlphBanX; this repo is an independent, MIT-licensed reference implementation — written without reading AlphBanX source, decompiling bytecode, or accessing their private repo.

[![License: MIT](https://img.shields.io/badge/license-MIT-brightgreen.svg)](./LICENSE)

---

## Why this exists

The companion repo [`openABX/openABX-frontend`](https://github.com/openABX/openABX-frontend) is a mainnet-only UI that talks directly to AlphBanX's live contracts. These reference contracts let us:

1. **Keep the protocol spec executable** — every claim in `docs/00-protocol-spec.md` has a corresponding contract test. If the spec is wrong, the tests fail.
2. **Exercise the frontend on testnet/devnet** — contributors without mainnet ALPH can deploy these contracts locally and drive the full flow end-to-end.
3. **Provide a reference bytecode for the auditors of AlphBanX's live protocol** — same algorithms, independently derived, can be diffed for behavior divergence.

## Status

**Pre-audit. Do not use with real funds.** A self-administered red team produced 91 findings (19 Critical); 11 Criticals are fixed, 8 remain open (snapshot-rebase cluster, CircuitBreaker wiring gap, burn-source bug). Remediation is ongoing.

## What's in here

```
contracts/         17 Ralph contracts — loan, staking, auction-pool, vesting, oracle, token
test/              155 unit tests via @alephium/web3-test
scripts/           devnet/testnet deploy + wiring scripts
docs/
  00-protocol-spec.md   Normative spec synthesised from the AlphBanX paper + GitBook
  03-reward-math.md     Index-math derivations for staking and auction-pool rewards
  04-deploy-runbook.md  Testnet deployment walkthrough
  adr/                  Architecture Decision Records (auction, sorted-loans, loan subs)
```

## Quick start

```bash
pnpm i
pnpm compile            # Ralph → artifacts/ts/
pnpm test               # 155 unit tests
pnpm devnet:start       # start Alephium devnet
pnpm deploy:devnet      # deploy everything locally
pnpm deploy:testnet     # deploy to testnet (requires TESTNET_PRIVATE_KEYS env)
```

## Clean-room discipline

- No JavaScript source from `app.alphbanx.com` was read.
- No Ralph bytecode has been decompiled.
- AlphBanX's own source repo has been **intentionally not accessed**.
- The protocol spec in `docs/00-protocol-spec.md` was synthesised from the public paper and GitBook; formulas were rederived from first principles.

## History

This repo was split out of [`openABX/openABX-frontend`](https://github.com/openABX/openABX-frontend) on 2026-04-24 to keep the frontend a pure UI-over-AlphBanX. Full pre-split history for `contracts/` is preserved here; commits touching `docs/` and `docs/adr/` prior to the split are traceable in the frontend repo up to commit `591f533`.

## License

[MIT](./LICENSE). Fork freely.
