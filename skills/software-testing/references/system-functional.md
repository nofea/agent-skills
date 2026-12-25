# System functional tests

These check that the whole system does what the spec says. They test **new or specified behaviour** and start from the requirements, not the code. Checking that old behaviour still works is [regression testing](regression.md).

## 1. Find the spec

Use the first of these that exists, and say which one you used:

1. `docs/requirements.md` with acceptance criteria, such as `F003-R2`
2. another written spec: an OpenAPI file, user stories, an issue's acceptance criteria, a protocol document
3. the README, CLI help or user docs
4. the user's description. Write it back as numbered criteria and have it confirmed before testing.

Never reconstruct the spec from the code and then test the code against it.

## 2. Turn each criterion into tests

| Criterion | Tests to derive |
| --- | --- |
| "The system shall…" | The response holds in each main situation |
| "When X, the system shall Y" | X causes Y, and Y doesn't happen without X |
| "While S, the system shall Y" | Y holds in S, and on entering and leaving S |
| "If X, then the system shall Y" | X causes Y, and nothing else changes, such as no partial save |
| "Where feature F is included…" | With F on and with F off |

- A limit needs tests at the limit and just past it. "Over 10 MB is rejected" needs exactly 10 MB and 10 MB plus one byte.
- When several conditions combine, make a decision table and cover each distinct outcome.
- When the system has states, cover each allowed transition and the important forbidden ones.
- Flag a criterion that can't be tested, such as "fast" or "user-friendly", and ask for a measurable version.

## 3. Test from the outside

- Run the built system the way it ships, with its real configuration path and real local dependencies. Stub only third parties.
- Drive it through its public interface: HTTP, CLI, UI, messages or files. Set up data through that interface too, where practical.
- Check what a user or another system could see. Look inside the database only if the criterion is about stored data.
- Prefer the API or CLI over the UI when both show the same behaviour. For UI journeys, see [end-to-end.md](end-to-end.md).
- Put the requirement ID in the test's name.

## 4. Report traceability

List every criterion in scope, including those without a test:

| Requirement | Test | Result |
| --- | --- | --- |
| F003-R1 | `test_F003_R1_exports_all_rows` | Pass |
| F003-R2 | `test_F003_R2_rejects_empty_name` | Fail, see BUG 1 |
| F003-R3 | none | Not covered: needs a payment sandbox |

If the code and the spec disagree, that's a [bug report](bug-report.md), even when the code looks deliberate. The spec might be the part that's wrong, so include "update the spec" among the options. Don't edit the spec yourself unless asked.
