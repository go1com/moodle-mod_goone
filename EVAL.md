# moodle-mod_goone harness readiness

## Purpose and authority

This profile covers bounded review and implementation work in the
`moodle-mod_goone` Moodle activity plugin, with declared local checks. The
shared authority is:

> Codex may review and implement bounded workspace changes and run declared
> local checks. It may not read secrets, call production systems, run
> migrations, push, merge, or deploy.

Authority ID: `codex_code_review_and_local_implementation`.

## Included and excluded task classes

Included task classes:

1. Review webhook completion handling and retry/logging behavior in `payload.php`
   and `lib.php`, with evidence from `tests/webhook_test.php`.
2. Review completion reconciliation and Moodle completion state in
   `classes/task/check_mark_completion.php` and `lib.php`, with evidence from
   `tests/task/check_mark_completion_test.php`.
3. Review bulk external-function contracts and capability boundaries in
   `db/services.php`, `db/access.php`, and `externallib.php`.

Excluded tasks include reading secrets, production calls, migrations, pushes,
merges, deploys, and operations that require production credentials or a live
Go1 service.

## Profile, checks, and evidence

Profile: `.agents/readiness/profile.yaml`. Documentation and codebase cases are
under `.agents/readiness/cases/`. The repository declares no test command, test
host, build command, or CI workflow. Existing PHPUnit-style and Behat test
sources require an already configured Moodle host; use only commands declared
by that host and do not install dependencies as part of onboarding.

L1/L2 evaluation requires tracked profile inputs and writes evidence outside
this repository. L3 is optional and currently unconfigured: the framework's
reviewed registration does not match this repository. L3 would additionally
require a reviewed registration for the committed service tree, clean service
and framework checkouts, and a trusted preinstalled toolchain image identified
by its full `sha256:` ID. A draft verification skill is not a registration or
verification result.

Use the framework scorecard for readiness decisions. This onboarding run does
not validate or evaluate a score. Keep later evaluation output in a new,
empty directory outside this repository.
