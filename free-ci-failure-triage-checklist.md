# Free CI Failure Triage Checklist

Before posting about a failed check, answer these five questions.

## 1. What Failed?

- Workflow:
- Job:
- Step:
- Test:
- Run URL:

If you cannot link the run, do not post yet.

## 2. What Class Is It?

Pick one:

- `code-actionable`
- `flaky`
- `auth-only`
- `infra-owned`
- `unknown`

Do not call something flaky without retry or history evidence.

## 3. What Evidence Matters?

Use only evidence that helps a reviewer decide:

- first failure line
- trace or screenshot
- retry result
- artifact link
- recent similar run

## 4. What Is The Smallest Next Action?

Choose one:

- fix code
- rerun
- quarantine
- ask maintainer for auth/infra rerun
- open a flaky-test issue

## 5. Would This Comment Help Without Money Attached?

If no, rewrite it.

A strong CI comment reduces uncertainty. A weak one just adds pressure.

## Full Kit

The full Flaky CI War Room Kit includes a no-dependency report generator, templates, Playwright/Cypress artifact checklist, quarantine plan, and maintainer-safe comments:

https://buy.polar.sh/polar_cl_O8W0JAM4YK7j1USSjXMFAMCtEdGYBQKbCfMo12Cswep
