# Free CI Failure Classifier

Use this before posting a CI comment. The goal is to avoid claiming a failure is code-actionable when it may be flaky, auth-only, infra-owned, or unknown.

## Five Failure Classes

| Class | Signals | Safe first action |
| --- | --- | --- |
| `code-actionable` | Unit, lint, typecheck, compile, or deterministic assertion failure tied to the diff | Fix or document before requesting review |
| `flaky` | Passes on rerun, timeout, intermittent selector/network timing, known flake label | Attach retry evidence and artifact links |
| `auth-only` | Vercel, Codecov, preview deploy, protected secret, fork permission, token missing | Ask for trusted rerun or maintainer-owned check |
| `infra-owned` | Runner outage, cache/registry/network issue, rate limit, service incident | Ask maintainer/infra owner for rerun or status |
| `unknown` | First failure line unclear, no retry, no artifacts, mixed signals | Collect first failing line, retry result, and artifacts |

## Copy/Paste Decision Card

```md
CI triage for <PR or issue>:

- Failing check:
- First failing line:
- Retry result:
- Artifact links:
- Current classification: code-actionable | flaky | auth-only | infra-owned | unknown
- Smallest next action:

I am not treating this as code-actionable until the classification is supported by evidence.
```

## When To Use The Full Kit

Use the full kit when the failure blocks review, repeats across PRs, needs a quarantine plan, or needs a maintainer-safe comment that distinguishes source-code risk from CI ownership.

Full kit: https://buy.polar.sh/polar_cl_O8W0JAM4YK7j1USSjXMFAMCtEdGYBQKbCfMo12Cswep
