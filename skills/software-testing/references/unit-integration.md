# Unit and integration tests

## Unit tests

A unit is a behaviour, not a class or a function. Test it through the interface its callers use.

- Lay each test out as arrange, act, assert, with one act.
- Use a table of cases when only the data differs. Give each case a name, so a failure says which one broke.
- Keep logic out of tests. A loop or a condition in a test can hide its own bug.
- Write expected values as literals. Don't recompute them with the same formula as the code.
- For errors, assert the type and the part of the message or code that callers rely on.

If something is hard to test, the design is usually the reason, such as a hard-wired clock or network call. Say so and suggest passing the dependency in. Restructure existing product code only if the task includes it.

## Test doubles

Prefer the real thing, then a fake, such as an in-memory store, then a stub. Use a mock that checks calls only when the call **is** the behaviour, such as "sends exactly one email".

- Replace only what's slow, unpredictable or outside your control: network, clock, randomness, third-party services.
- Don't mock the code under test, or simple values.
- Don't mock a library's internals. Wrap it in your own small interface and replace that.
- A double can drift from what it replaces. Cover the real thing with at least one integration test.

## Integration tests

Write one wherever your code crosses a boundary: a file, process, database, queue, HTTP API or CLI.

- Use real local services where practical, in disposable containers. For databases, see [database.md](database.md).
- For a third-party API, run a local stub server at the HTTP level. Base its replies on the provider's documentation or a recorded reply with secrets removed. Never call a live paid or production API from the suite.
- Test the failures that happen only at boundaries: timeouts, refused connections, malformed replies, partial writes, duplicate messages and retries.
- Use random free ports and temporary directories, so parallel runs don't collide.
- Wait for a condition, with a time limit. Never wait for a fixed time.
- When two services are owned by different teams, use contract tests so that each side can check the agreement alone.

For a CLI, run the built program and check its exit code, stdout, stderr and the files it writes.

## Concurrency

Run the language's race detector or sanitizers where they exist. Force the ordering you care about with barriers or latches rather than hoping that repeated runs hit it.
