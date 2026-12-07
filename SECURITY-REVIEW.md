# Security review: GHSA-xwg4-73v4-xw9w

Reviewed: 2026-12-07

## Finding

| Severity | Component | Evidence | Assessment |
|----------|-----------|----------|------------|
| High | `nanoid` 3.3.11 (transitive) | `frontend/package-lock.json:11698` | Affected by integer overflow in `nanoid(size)`; upgrade to 3.3.12 or later in the 3.x line. |

The vulnerable package is present in the frontend lockfile as a transitive dependency of PostCSS. It is not declared directly in `frontend/package.json`. No direct `nanoid(...)` calls were found in application source, so a reachable exploit path was not established.

The advisory describes process-wide loss of ID randomness if attacker-controlled input reaches `nanoid(size)` with a value at or above 2^31. The impact therefore depends on an application path passing untrusted input to that argument.

## Recommended remediation

Update the frontend lockfile so the resolved `nanoid` version is at least 3.3.12, then verify the installed dependency tree (for example, with `npm ls nanoid`) and rerun the frontend build and tests.

## References

- [GitHub Advisory GHSA-xwg4-73v4-xw9w](https://github.com/advisories/GHSA-xwg4-73v4-xw9w)
- [CVE-2026-73086](https://nvd.nist.gov/vuln/detail/CVE-2026-73086)
