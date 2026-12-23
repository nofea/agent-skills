# Fallbacks

Use these steps when the host doesn't have `grilling`, `tdd` or `code-review`. When it does, use the skill. The rules in [build-loop.md](build-loop.md#hard-rules) apply either way: in particular, ask one question at a time.

## Grilling

Use this in place of the `grilling` skill, to settle a decision or something unclear with the user.

1. List what's undecided. Order it so each question only depends on answers you already have.
2. Ask **one** question per message, in the [question format](build-loop.md#asking-the-user). Word it so that "yes" accepts your recommendation.
3. Wait for the answer. Don't ask the next question in the same message, and don't assume an answer.
4. Write the answer into the right spec straight away. A settled answer can change which questions are still needed, so re-check the list.
5. Look facts up yourself (code, docs, tools). Only decisions go to the user.
6. Stop when nothing is undecided, and sum up what was decided in two or three lines.

## Tests first

Use this in place of `tdd`.

1. **Red:** write one test for one acceptance criterion, named after its ID. Run it and watch it fail for the expected reason.
2. **Green:** write the least code that makes it pass. Run the test file.
3. **Refactor:** tidy the code and the tests while they stay green, following `readable-code` and `simple-software-design`.
4. Repeat for the next criterion. Run the full suite (`make test`) at the end of each task.
5. Test behaviour through public interfaces, not internals. Add an integration test wherever a criterion crosses a boundary such as a file, a network call or a CLI.

## Review

Use this in place of `code-review`. Review `git diff` plus every untracked file (`git status --porcelain`). For a PR, review the diff between the PR's branch and its base branch.

For each changed hunk, check:

- **Spec conformance:** does it do what the acceptance criterion says, all of it and nothing that `product.md` lists as a non-goal?
- **Correctness:** off-by-one errors, null or empty inputs, error paths, concurrency, resource cleanup and units.
- **Security:** input validation at trust boundaries, injection, secrets in code or logs, authorization checks and unsafe defaults, all against `security.md`.
- **Tests:** is each criterion's test real? Would it fail if the code were wrong?
- **Project rules:** `AGENTS.md` conventions and `make lint` cleanliness.

Write each finding as `file:line — what's wrong — the concrete failure scenario`. Then triage it as described in [build-loop.md](build-loop.md#the-cycle-one-milestone-at-a-time), step 8.

## Spec review

Use this in place of `egm`. Keep the idea of fresh eyes: the reviewer must not see the conversation that produced the specs.

1. If the host can start subagents, start one helper and give it **only** the paths of the spec files to review and the project root. Don't give it any summary of the conversation. Ask it to read the specs and the code they refer to and report findings. Otherwise, review the specs yourself, and look only at the files.
2. Check:
   - **Completeness:** every milestone has features and tasks; every feature has EARS criteria; every task names its requirement IDs and how it's verified.
   - **Testability:** each criterion has a clear trigger and an observable response.
   - **Consistency:** no contradictions between specs, no broken links or IDs, and the requirements index matches the sections.
   - **Hidden assumptions:** users, data, scale, failure behaviour or platforms that the specs rely on but never state.
   - **Security:** trust boundaries, assets and threats in `security.md` that cover what the requirements add.
   - **Risks:** anything that would be hard to build as specified, or hard to change later.
3. Triage the findings as described in [spec-review.md](spec-review.md#triage).
