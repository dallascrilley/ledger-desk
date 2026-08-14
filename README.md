# Ledger desk

Invoice-vs-ledger mismatch desk. A human accepts or rejects each proposed match. Nothing auto-applies.

This repo is a **blank Next.js canvas**. The product is built by [Foreman](https://github.com/dallascrilley/eve-software-factory) (eve software factory): label an issue `factory`, or hand the same work item to the local TUI.

## What to build

An operator loads two fixture sources (invoices and ledger entries) and sees mismatches. Each mismatch has a proposed resolution from a **deterministic matcher** (same vendor, date within 3 days, amount compared in cents). The operator accepts, or rejects with a reason. Every decision appends to an audit log. Source fixtures are never mutated.

### Acceptance

- Seed fixtures include: one exact pair (omit from the mismatch list), one amount disagreement with a proposed pair, one unmatched invoice, one unmatched ledger row.
- Matcher is a pure function. `proposal_source` is `"rule"` in v1 (`"model"` is a later factory issue).
- Reject without a reason is rejected by the API (400). Second decision on the same mismatch is 409.
- CI runs lint, typecheck, and tests. Tests cover matching, accept/reject, and audit append. Frozen matcher cases stay green.
- No auth, no live QuickBooks/Copper, no payment capture, no LLM caller in v1.

### First factory issue

See [docs/FACTORY.md](docs/FACTORY.md).

## Local

```bash
pnpm install
pnpm dev
```

`pnpm lint` and `pnpm exec tsc --noEmit` must stay green. Add `pnpm test` when the factory lands tests.
