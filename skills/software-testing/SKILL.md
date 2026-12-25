---
name: software-testing
description: Writes, runs and maintains tests for software projects in any language, covering unit, integration, system functional tests traced to the spec, regression, database, end-to-end and UI, property-based, fuzz, performance and load tests. It runs the tests for real, reports what ran, and turns each bug it finds into a detailed report with the root cause and steps to reproduce, leaving the fix decision to the user or calling agent. Use whenever adding a feature, fixing a bug or refactoring code, and when the user asks to write, add, run, fix, debug or review tests, check coverage, test against the spec or requirements, write tests first (TDD), reproduce a bug, chase a flaky or failing test, test a migration or query, or run a benchmark or load test. Not for setting up a project's test tooling from scratch (use scaffold-project if installed), or for security scanning.
---

# software-testing

Write tests that fail when the software is wrong, run them, and report exactly what happened.

This skill owns what to test, how to run it and how to report it. Style belongs to `readable-code` and structure to `simple-software-design`, when they're installed.

## Rules that always apply

1. **Never claim a result you didn't see.** A test counts as passing only if you ran it and the output shows it ran. A run that matched zero tests is not a pass.
2. **Take expected values from the spec, not from the code.** Copying the code's current output into an assertion only proves that the code does what it does. The one exception is a [characterisation test](references/regression.md#characterisation-tests), labelled as one.
3. **Never weaken a test to make it pass.** Don't loosen an assertion, delete or skip a test, add retries, raise a timeout or refresh a snapshot unless you can say why the test itself was wrong.
4. **Report bugs, don't fix them.** See [When a test finds a bug](#when-a-test-finds-a-bug).
5. **Test only against safe targets.** Never point tests at production or shared data. Check the target before any test that writes, deletes, migrates or generates load. Don't use real personal data or secrets in fixtures.
6. **Use the project's tools.** Follow its framework, layout, naming and commands. Ask before adding a test framework or another new dependency.

## Steps

### 1. Learn how this project tests

- Read `AGENTS.md`, `CLAUDE.md` or `CONTRIBUTING.md`, the `Makefile` or package scripts, the CI config, and two or three existing tests near the change.
- Find the spec: `docs/requirements.md`, an issue, API docs, or the user's request.
- Run the existing suite, or the relevant part if it's slow, **before changing anything**. Note failures that were already there, so they don't get mixed up with yours.

If the project has no test setup, propose the language's usual framework and ask before adding it.

### 2. Decide what to test

List the behaviours before writing code. For each one, consider:

- the normal case
- boundaries: empty, one, maximum, just past the maximum
- invalid input and error paths, including what must **not** change after a failure
- state, ordering, repetition and concurrency, where they matter
- permissions, where access is controlled

Put the riskiest behaviour first. Skip trivial code, such as plain getters, and anything the framework or compiler already guarantees.

If the spec doesn't say what should happen, don't invent it. Ask the user, or return the question to the calling agent.

### 3. Choose the kind of test

Use the cheapest kind that would really catch the failure. Read the reference before writing that kind.

| What you need to know | Kind | Reference |
| --- | --- | --- |
| Is this logic right? | Unit | [unit-integration.md](references/unit-integration.md) |
| Do these parts work together? | Integration | [unit-integration.md](references/unit-integration.md) |
| Does the system do what the spec says? | System functional | [system-functional.md](references/system-functional.md) |
| Does what worked before still work? | Regression | [regression.md](references/regression.md) |
| Are queries, constraints, transactions and migrations right? | Database | [database.md](references/database.md) |
| Can a user complete this critical journey? | End-to-end, UI | [end-to-end.md](references/end-to-end.md) |
| Does a rule hold for inputs nobody thought of? | Property-based, fuzz | [property-fuzz.md](references/property-fuzz.md) |
| Is it fast enough, and does it hold under load? | Performance, load | [performance.md](references/performance.md) |

Most changes need only unit and integration tests. Say so if you leave out a kind that the change seems to call for.

### 4. Write the tests

- **New behaviour:** write the test first and watch it fail for the expected reason. Then write the least code that passes it, and tidy up while it stays green. Take one behaviour at a time.
- **Bug fix:** first write a test that reproduces the bug and fails. The fix is done when that test passes.
- **Existing code:** the test may pass straight away. Prove it can fail: break the code briefly, or change the expected value, watch it go red, then restore it. Check the diff to confirm that you restored it.

Each test should:

- check one behaviour, and have a name that says what's expected and when
- include the requirement ID, if the project has them, such as `test_F003_R2_rejects_empty_name`
- go through the public interface, not private details
- assert the specific result, not just that nothing was thrown
- run alone and in any order, creating its own data and cleaning up after itself
- control time, randomness, time zone and network, and never sleep to wait for something

### 5. Run them

Use the project's own commands. [runners.md](references/runners.md) has the commands for each language and the ways a run can look green without testing anything.

1. Run the new test alone.
2. Run its file or module.
3. Run the full suite with the project's command, such as `make test`. Then run the wider check if there is one, such as `make check`.

Read the output, not only the exit code. Confirm that the number of tests went up as expected, and look for skipped tests and warnings. Give anything that could hang a time limit. If you can't run something, say what and why, and give the command for it.

### 6. Work out each failure

Read the whole error first, then decide which of these it is:

| Cause | What to do |
| --- | --- |
| The code you're writing for this task isn't finished or is wrong | Fix it. That's normal development. |
| The test is wrong | Fix the test, and say what was wrong with it. |
| The environment is wrong, such as a missing service or tool | Fix the setup if it's yours to fix. Otherwise, report it. |
| The test is flaky | Find the cause. See [regression.md](references/regression.md#flaky-tests). |
| The product code has a bug | Report it, as below. |

Don't guess between "wrong test" and "wrong code". The spec decides. If the spec is unclear, ask.

### 7. Report

Keep it short, and put failures first:

- what you ran: the commands, and how many passed, failed and were skipped
- each bug found, as a full [bug report](references/bug-report.md)
- the tests added or changed, and the behaviour or requirement each one covers
- what isn't covered, what you couldn't run, and failures that were there before you started

## When a test finds a bug

This covers bugs in code that already existed. It doesn't cover the code you're writing for the current task, or a bug you were asked to fix.

1. **Leave the product code alone**, however obvious the fix looks.
2. **Confirm it.** Reproduce it at least twice, and check the expected behaviour against the spec.
3. **Find the root cause.** Trace it to the line where things first go wrong, not only where the error shows up. Temporary logging is fine if you remove it afterwards.
4. **Write the full report** using [bug-report.md](references/bug-report.md): the evidence, the root cause, exact steps to reproduce, the impact and the options for fixing it.
5. **Keep the failing test.** Leave it failing and point to it in the report. Mark it as an expected failure only after someone decides to defer the fix. It never counts as coverage while it's marked.
6. **Hand over the decision.** The user decides, or the calling agent does by its own rules. Continue with other tests that the bug doesn't block.

If they choose to fix it, the failing test is already the reproduction. Apply the fix, watch the test pass, and run the full suite.

## Reviewing existing tests

When asked to review tests or coverage, report first and change nothing until the user agrees. Look for:

- tests that can't fail: no assertion, an assertion on a mock's own return value, or a swallowed exception
- requirements, error paths and boundaries with no test
- tests tied to internals, which break when code is refactored without changing behaviour
- skipped, flaky or order-dependent tests
- slow tests that a cheaper kind could replace

Use coverage to find untested code, never as proof of quality. Don't write tests just to raise the number.
