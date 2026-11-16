# ADR-016 — Delivery-chain enforcement without branch protection

## Status
ACCEPTED — 2026-11-16 (P0-05). Records a constraint that already exists; it changes no
application code.

## Context
The requested delivery hardening was: protect `main`, require the CI checks, keep
Dependabot, enable secret scanning and CodeQL. On this repository that request is only
partly satisfiable, and the reason is the plan, not the code:

- the repository is private and owned by a **Free personal account**;
- branch protection and repository rulesets answer `403` on that plan;
- secret scanning / push protection and code scanning answer `404`/`403`;
- GitHub CodeQL requires GitHub Code Security, which is unavailable here.

`ci-required` in `.github/workflows/backend-ci.yml` therefore *reports* a single
aggregated result; nothing makes it *block*. Reading a green pipeline as "merging is
impossible without green CI" would be wrong, and this ADR exists so that mistake is not
made.

## Decision
1. **The server-side lock is not available; do not pretend it is.** No document, badge or
   report may describe `main` as protected while this plan is in place.
2. **Compensate locally, where a gate can still stop something.** `.githooks/pre-push`
   runs `ktlintCheck` and gitleaks on exactly the refs being pushed, and fails closed when
   a tool is missing (`SKIP_HOOKS=1` is the documented, visible bypass). `pre-commit` and
   `commit-msg` keep the pushed history clean and conventional. `scripts/setup-dev.sh`
   installs them in one command, because `core.hooksPath` is not versioned.
3. **Compensate in CI with free equivalents.** gitleaks over the full history replaces
   GitHub secret scanning; Semgrep CE replaces CodeQL; Dependabot stays for dependency
   updates. Their limits are stated in `docs/09-devops/ci-cd.md`: pattern/taint analysis,
   no interprocedural bytecode analysis, detection after the fact rather than push
   protection.
4. **Keep the single aggregate check.** `ci-required` fails closed on `skipped` and
   `cancelled`, so it becomes a usable required check the day protection is available,
   with no workflow change.
5. **`paths-ignore` is incompatible with making `ci-required` required.** P1-09 ignores
   Markdown-only changes so a docs edit does not pay for six jobs. A docs-only pull request then
   reports no `ci-required` at all, and GitHub leaves a required check in *Expected* forever —
   the PR becomes unmergeable. Removing that `paths-ignore` block is a precondition of step 6.
6. **Revisit when the owner changes plan or host.** GitHub Pro unlocks rulesets on a
   private personal repository; an organisation unlocks GHAS. Alternatively a host whose
   Free tier protects private branches. Until then this is an accepted residual risk.

## Consequences
- A direct push to `main` is never prevented, only visible afterwards.
- A secret that passes the local hook reaches GitHub and must be rotated; there is no
  push protection to stop it.
- A red `ci-required` can be merged by anyone with write access.
- Review discipline is a human control, not a technical one, for this phase.

## Reversal
When branch protection or a ruleset becomes available: enable it, require `ci-required`
and `codeql` (if Code Security is enabled), record the change here, and narrow §2 to the
checks that remain useful locally.
