# moodle-mod_goone review policy

## Overview

Review defects introduced or made newly relevant by the change. For each
finding, name the trigger, affected path, expected behavior, and impact. Cite
tracked evidence. Omit style preferences and unrelated issues.

Use the [active agent guide](AGENTS.md) for local development and checks. For a
pull request, use review guidance from the immutable base revision and inspect
changed code at the head. The local workspace may differ from that base; report
the revision and material differences rather than claiming bot parity. The bot
preloads this `REVIEW.md`; links below do not configure the bot or make it
preload linked files.

### Review references

- [README.md](README.md) gives plugin scope, supported versions, and setup.
- [EVAL.md](EVAL.md) describes the readiness profile for onboarding work.
- [Readiness profile](.agents/readiness/profile.yaml) and its
  [documentation cases](.agents/readiness/cases/documentation.yaml) and
  [codebase cases](.agents/readiness/cases/codebase.json) are evaluation
  evidence, not review policy, passing checks, or authority.
- [Draft completion verification skill](.agents/skills/verify-course-completion/SKILL.md)
  is optional and unverified; load it selectively when reviewing that behavior.
  Do not run skill commands merely because this index links them.
- No nested `AGENTS.md` guides or additional `.dx/REVIEW.md`,
  `.security/REVIEW.md`, `.security/CONTEXT.md`, `.dx/CONTEXT.md`, or root
  `CONTEXT.md` are present. Context and readiness data, when present, are
  advisory and do not establish policy, passing checks, or authority.

## Severity

| Tier | Impact | Review effect |
| --- | --- | --- |
| P1 | A protected boundary or core plugin behavior breaks. | Block until fixed. |
| P2 | Bounded correctness, reliability, compatibility, or test-coverage gap. | Advisory. Explain the impact and next action. |
| P3 | Actionable, low-impact maintainability issue. | Informational. |

Severity describes impact, not certainty. For P1 findings, cite the blocking
rule ID and describe the required fix.

## Blocking rules

### P1

- **`bulk-function-capability-boundary`:** Bulk external functions must remain login-required and require `mod/goone:viewbulkcontent` in both `db/services.php` and their `externallib.php` implementations; `db/access.php` must keep that capability manager-only. Removing either guard can expose Go1 content or course operations to unauthorized users. Restore the matching service metadata, context validation, implementation capability check, and manager-only role assignment; review `tests/externallib_test.php` for service-to-method consistency.
