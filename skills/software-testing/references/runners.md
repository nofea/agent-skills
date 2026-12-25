# Test runners

Use the project's own command first, such as `make test` or `npm test`. Use these to run a single test, or when the project has no command for what you need. Options change between versions, so check `--help` or the official docs if one fails.

## Runs that look green but tested nothing

- **The filter matched nothing.** Several runners still exit 0. Always read the test count.
- **The result was cached.** Go and Gradle skip tests whose inputs haven't changed.
- **The tests weren't found,** because of a wrong file name, folder or missing registration.
- **They were skipped,** because a service, tag or environment variable was missing.
- **A pipe hid the failure.** `test-command | tail` returns the exit code of `tail`. Use `set -o pipefail`.
- **Old code was tested.** Rebuild, and check that the installed package isn't being tested instead of the source.
- **An async test wasn't awaited,** so it finished before its assertion ran.

## Commands

| Runner | One test | Coverage | If nothing matches |
| --- | --- | --- | --- |
| pytest | `pytest path/test_x.py::test_name` | `--cov=<pkg> --cov-branch` (pytest-cov) | Exits 5, or 4 for an unknown test name |
| Vitest | `npx vitest run path -t "name"` | `--coverage` | A wrong path exits 1. A wrong `-t` skips every test and **exits 0** |
| Jest | `npx jest path -t "name"` | `--coverage` | A wrong path exits 1. A wrong `-t` skips every test and **exits 0** |
| Go | `go test ./pkg -run '^TestName$' -count=1 -v` | `-cover` | **Exits 0** with "no tests to run" |
| Cargo | `cargo test name -- --exact` (full path, such as `module::tests::name`) | `cargo llvm-cov` | **Exits 0** with "0 passed" |
| .NET (VSTest) | `dotnet test --filter "FullyQualifiedName~Name"` | `--collect:"XPlat Code Coverage"` | **Exits 0** with a warning |
| Gradle | `./gradlew test --tests 'pkg.Class.method'` | JaCoCo plugin | Fails |
| Maven | `mvn test -Dtest='Class#method'` | JaCoCo plugin | Fails |
| CTest | `ctest --test-dir build -R 'regex' --output-on-failure` | gcov or llvm-cov | **Exits 0** unless you add `--no-tests=error` |
| GoogleTest | `./tests --gtest_filter='Suite.Name'` | gcov or llvm-cov | Usually **exits 0** with "0 tests" |
| PHPUnit | `vendor/bin/phpunit --filter name` | `--coverage-text` | Depends on version and settings |
| Swift | `swift test --filter Name` | `--enable-code-coverage` | Usually **exits 0** |

In a .NET project on Microsoft.Testing.Platform, the filter options depend on the framework, and exit code 8 means that no tests ran.

For Unity, Unreal and Godot, use the project's `make test`. Read the results file as well, because their exit codes aren't reliable.

## Useful checks

| Need | How |
| --- | --- |
| Ignore cached results | Go `-count=1`, Gradle `--rerun` |
| Random order | Go `-shuffle=on`, pytest with `pytest-randomly`, Vitest `--sequence.shuffle`, GoogleTest `--gtest_shuffle` |
| Repeat to catch flakiness | Go `-count=50`, GoogleTest `--gtest_repeat=50`, or a shell loop that stops at the first failure |
| Races and memory errors | Go `-race`, C and C++ `-fsanitize=address,undefined` or `-fsanitize=thread` |

## Libraries for special kinds of test

Ask before adding one.

| Language | Property-based | Fuzzing | Benchmarks |
| --- | --- | --- | --- |
| Python | Hypothesis | Atheris | pytest-benchmark |
| TypeScript, JavaScript | fast-check | Jazzer.js | Vitest `bench`, tinybench |
| Go | rapid | built in: `go test -run '^$' -fuzz '^FuzzName$' -fuzztime 60s ./pkg` | built in: `go test -run '^$' -bench . ./pkg` |
| Rust | proptest | cargo-fuzz (needs nightly) | Criterion |
| C, C++ | RapidCheck | libFuzzer, AFL++ | Google Benchmark |
| Java, Kotlin | jqwik, Kotest | Jazzer | JMH |
| C# | FsCheck, CsCheck | SharpFuzz | BenchmarkDotNet |

For HTTP load tests, k6, Locust and Gatling are common choices.

## Marking a known failure

Use this only after someone decides to defer a bug, and include the bug's ID or a reason. Prefer a marker that fails once the bug is fixed, so the test gets turned back on.

| Runner | Marker |
| --- | --- |
| pytest | `@pytest.mark.xfail(strict=True, reason="…")` |
| Vitest | `test.fails(…)` |
| Jest | `test.failing(…)` |
| Catch2 | `[!shouldfail]` tag |
| CTest | `WILL_FAIL` property |
| Others | A skip with a reason, such as Go's `t.Skip`, Rust's `#[ignore = "…"]` or xUnit's `Skip = "…"`. List these in the report, because nothing flags them later. |
