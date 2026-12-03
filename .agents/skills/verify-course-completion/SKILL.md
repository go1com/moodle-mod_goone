---
name: verify-course-completion
description: Draft local verification plan for the Go1 Moodle completion task using existing Moodle PHPUnit tests.
---

# Verify Moodle course completion reconciliation

**Status: draft L3 skill.** This skill has not been registered, run, or
verified. Do not report L3 evidence from this file. A reviewed framework
registration must identify this repository, the approved service tree, the
Moodle PHPUnit entry point, and the required assertions before an L3 run.

## Scope

The target behavior is the scheduled reconciliation in
`classes/task/check_mark_completion.php`, which reads completed Go1
enrollments and updates Moodle activity completion for matched enrolled users.

Use the existing test class `mod_goone\task\check_mark_completion_test`
in `tests/task/check_mark_completion_test.php`. A focused verification should
include these existing methods:

- `test_completed_enrolment_completes_the_activity`: a completed enrollment
  updates the Moodle completion state.
- `test_enrolment_that_is_not_completed_is_skipped`: an in-progress enrollment
  leaves Moodle completion unset.
- `test_go1_failure_makes_the_task_fail`: an unavailable Go1 response produces
  a failed task result.
- `test_error_for_one_enrolment_does_not_stop_the_task`: one bad enrollment
  reports a failure while a later valid enrollment is still processed.

## Preconditions and limits

Run only from an already configured Moodle test host that has this plugin
installed at `mod/goone` and whose own instructions declare the PHPUnit
invocation. This plugin does not declare a test command or provide the Moodle
host. Do not guess flags, install dependencies, or contact Go1. The listed
tests use Moodle's `curl::mock_response()` for Go1 API responses; they do not
verify live API behavior, webhook signature handling, Behat browser flows, or
the whole plugin.

The current framework has no reviewed registration for
`go1com/moodle-mod_goone`, so this draft is not executable as framework L3.
Keep `gates.verification.case` absent until a reviewed registration matches
the committed service tree and its required test assertions.
