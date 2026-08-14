# Factory work item

Paste this as a GitHub issue on `dallascrilley/ledger-desk` and label it `factory`. Or paste it into Foreman's local TUI (`pnpm dev` in the factory repo).

## Title

Build the invoice/ledger mismatch desk from README.md

## Body

Build the product described in README.md of this repository.

Scope for this issue (one draft PR):

1. Seed `data/invoices.json` and `data/ledger.json` with the four situations in the README (exact pair, amount disagreement, unmatched invoice, unmatched ledger). `data/audit.json` starts as `[]`.
2. Pure matcher: same vendor (case-insensitive trim), date within 3 days, amounts in integer cents. Exact matches omitted from the mismatch list. Amount disagreements get a proposed pair with `proposal_source: "rule"`. Do not mutate inputs.
3. Frozen cases in `evals/matcher-cases.json`, asserted by tests. Include a 1-cent amount gap that is still a mismatch in this PR (tolerance is a later issue).
4. `GET` mismatches and a page that lists them. `POST` accept/reject. Reject requires a reason. Append-only audit. Never write invoices or ledger files. Duplicate decision on the same mismatch id returns 409.
5. Wire `pnpm test` into CI alongside lint and typecheck.

Out of scope: auth, vendor APIs, LLM matching, $0.01 tolerance, Vercel deploy of this app.

When Reviewer passes, open a draft PR against main.
