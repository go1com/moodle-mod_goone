# moodle-mod_goone development guide

## Purpose and layout

This Moodle activity plugin connects Go1 learning content to Moodle courses and
completion tracking. The main request and completion paths are in `payload.php`,
`externallib.php`, and `lib.php`; Moodle scheduled tasks live in `classes/task/`.

Read [README.md](README.md) for supported versions and setup context. Read
[REVIEW.md](REVIEW.md) before reviewing or changing behavior. Read `EVAL.md`
when editing this service's readiness profile.

Relevant tests include `tests/webhook_test.php`,
`tests/externallib_test.php`, `tests/task/check_mark_completion_test.php`, and
the browser scenarios under `tests/behat/`.

## Runtime and local checks

- Supported runtime: Moodle 4.5–5.3 and PHP 8.1–8.4 (`README.md`,
  `version.php`).
- Setup prerequisites: a compatible Moodle installation with this plugin in
  `mod/goone`; PHP tests use Moodle's `advanced_testcase` framework.
- Build command: none is declared in this repository.
- Focused and full test commands: none are declared in this repository. Test
  sources include PHPUnit-style Moodle tests and Behat features, but this
  plugin does not provide a Moodle test host, runner configuration, or CI
  workflow. Use only a command established by the host Moodle checkout; do not
  guess a command or install dependencies to make one available.

Several completion and webhook tests replace Go1 HTTP responses with Moodle's
`curl::mock_response()`. That protects those tests from live Go1 requests; it
does not establish that every test is offline. Do not use production systems or
credentials for local verification.

## Change boundaries and recovery

The default authority permits bounded workspace edits and declared local
checks. It does not permit reading secrets, production calls, migrations,
pushes, merges, or deploys. Keep bulk external functions behind the
`mod/goone:viewbulkcontent` capability and logged-in service declarations; see
`db/services.php`, `db/access.php`, and `externallib.php`.

When a host-provided check fails, preserve its diagnostic, trace the owning
implementation and the nearest focused test, correct the cause, and rerun that
check. If the Moodle test host or its established command is unavailable, stop
and report that limitation. Do not weaken checks or substitute a live service.
