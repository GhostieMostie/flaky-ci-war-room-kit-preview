# Flaky CI War Room Kit

A practical CI failure triage system for GitHub Actions, Playwright, Cypress, and open-source PR review.

Use it when a failed check is blocking review and the thread needs evidence, not another vague "CI failed" comment. The kit turns failed checks into maintainer-ready reports with failure class, artifact links, retry evidence, owner guess, and the smallest useful next action.

## Buy This If

- A PR is blocked by red CI and nobody has classified the failure.
- Playwright or Cypress failures might be flaky but need evidence before quarantine.
- Vercel, Codecov, preview deploys, or protected secrets are failing on forks.
- You need to explain why a failure is code-actionable, auth-only, infra-owned, flaky, or unknown.
- You want a reusable report generator instead of rewriting CI comments from scratch.

## What It Helps With

- Classify CI failures before posting a comment.
- Separate code-actionable failures from auth-only or infrastructure-owned failures.
- Turn flaky Playwright/Cypress runs into focused issues.
- Decide when to retry, quarantine, fix, or escalate.
- Protect paid-contributor reputation by avoiding false CI claims.

## Included In The Paid Kit

- No-dependency CI war-room report generator.
- Sample JSON brief for failed GitHub Actions runs.
- CI failure report template.
- Maintainer-safe CI comment template.
- Auth-only CI note.
- Flaky-test issue template.
- Quarantine plan.
- Failure cost calculator.
- Playwright/Cypress artifact checklist.
- Ten-minute CI triage workflow.

## Free Preview

- [Free CI failure triage checklist](./free-ci-failure-triage-checklist.md)
- [Free CI failure classifier](./free-ci-failure-classifier.md)
- [Sample CI failure brief](./sample-ci-failure-brief.json)
- [Request a CI template or workflow](https://github.com/GhostieMostie/flaky-ci-war-room-kit-preview/issues/1)

## Before / After

Weak CI comment:

> CI is failing. Looks like Vercel/Playwright. Please rerun.

War-room comment:

> Failure class: auth-only preview deploy. Evidence: forked PR cannot access protected Vercel token; unit tests pass locally; no source diff touches deployment config. Smallest next action: maintainer rerun from trusted branch or ignore preview-only failure for review. Risk: if trusted rerun fails, reclassify as code-actionable.

## Generated Output Shape

The paid generator turns a JSON failure brief into a report folder. A short excerpt looks like this:

```md
## Failure Class

auth-only

## Evidence

- Workflow: Vercel Preview
- Forked PR has no access to protected deployment secret.
- Local validation: npm test -- upload-validation

## Smallest Next Action

Ask a maintainer to rerun from a trusted context before treating this as a code failure.
```

The new decision-card flow gives you a shorter first-pass answer before a full report:

```md
Classification: auth-only
Decision: ask for trusted rerun before treating preview failure as code-actionable.
Safe comment: forked PR cannot access protected Vercel token; source diff does not touch deploy config.
```

## Not The Right Kit?

If the problem is broader PR evidence, reproduction notes, bounty claim safety, and reviewer risk packaging, use the [Open-Source Maintainer CI and QA Kit](https://github.com/GhostieMostie/open-source-maintainer-ci-qa-kit-preview).

## Get The Full Kit

Full kit = generator + templates + workflows for turning one CI failure into a maintainer-ready action pack. Launch price: `$49`.

https://buy.polar.sh/polar_cl_O8W0JAM4YK7j1USSjXMFAMCtEdGYBQKbCfMo12Cswep

## Responsible Use

This kit helps you present CI evidence clearly. It does not guarantee merge, review, acceptance, assignment, bounty approval, or payment.

Do not include secrets, private customer data, or unreleased maintainer conversations in generated reports.
