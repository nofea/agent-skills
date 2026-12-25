# Regression tests

These check that behaviour that worked before still works.

## A test for every fixed bug

Each bug fix comes with a test that fails without the fix and passes with it.

- Reproduce the bug at the cheapest level that really shows it.
- Name the behaviour, and mention the bug's ID if it has one.
- Prove it: run the test without the fix and see it fail. Don't use `git stash` or `git checkout` for this if there are uncommitted changes that aren't yours. Undo the fix by hand and then restore it.

## Running the regression suite

1. Get a baseline before the change: which tests pass, fail and are skipped.
2. After the change, run the tests closest to it first, then the full suite.
3. Compare the two runs. A test that went from pass to fail is a regression. One that went missing or became skipped needs explaining too.
4. If the full suite is too slow to run, pick tests by what the change can reach: callers of the changed code, users of the changed data, and the critical journeys. Say what you left out.

To find when a regression came in, use `git bisect` in a separate worktree, so that the user's working tree isn't disturbed. Ask first, and remove the worktree afterwards.

## Characterisation tests

Use these before refactoring code that has no tests and no spec. They record what the code does today, right or wrong.

- Label them clearly, for example `characterises_current_rounding`.
- Cover the paths that the refactoring touches.
- If the recorded behaviour looks wrong, report it as a possible bug. Don't quietly make it official.

## Snapshot tests

- Use them for output that's large and stable. A few direct assertions are usually better.
- Remove dates, IDs and paths, which change between runs.
- Never update a snapshot in bulk. Read each difference and confirm that it was intended.

## Compatibility

When others rely on an interface or format, keep samples from older versions, such as saved files, API requests and configuration, and test that they still work.

## Flaky tests

A flaky test passes and fails on the same code. It's a bug in the test or in the product, so don't dismiss it.

1. Run it many times, alone and with the suite, in fixed and random order. Record the failure rate and the seed.
2. Look for the usual causes: shared state, test order, real time, fixed waits, unordered results, port clashes, and races in the product code.
3. If the race is in the product, write a [bug report](bug-report.md). If the test is at fault, fix the cause.
4. Run it again at least as many times as it took to see the failure several times over.

Automatic retries hide the problem. If the user wants to quarantine a test, keep it visible, with a reason and an owner.
