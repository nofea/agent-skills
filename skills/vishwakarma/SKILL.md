---
name: vishwakarma
description: Vishwakarma is a builder agent that turns a project's specs into working software and keeps cycling (design, test first, code, make check, review, fix) one milestone at a time until the product matches the spec. This skill is its launcher. It checks the skills it builds with, installs the Vishwakarma subagent where the coding agent supports one, makes sure docs/ specs exist (scaffolding them if not), interviews the user one question at a time to fill gaps, reviews the specs with fresh eyes (Google's elephant-goldfish egm plugin when installed), then runs the build and passes the agent's questions to the user. It never commits or pushes. Use when the user says "use Vishwakarma", "/vishwakarma", "build this from the spec", "implement the spec", "build milestone M2", "keep going until it matches the spec", "review the specs", or asks an agent to build a whole product or milestone from docs/ specs. Not for one small edit or bug fix, for scaffolding alone (use scaffold-project), or for design discussion with no build.
---

# vishwakarma

Launch Vishwakarma, the builder. Vishwakarma builds a project from its specs in `docs/` and repeats the development cycle until the product matches them. The build loop itself is in [build-loop.md](references/build-loop.md). This file covers setting the run up and talking to the user.

## Rules for the whole run

- **One question at a time.** Whenever the user has to decide something, ask exactly one question, give your recommended answer, and wait for the reply before asking the next. Use the `grilling` skill if it's installed, but still one question per message: it asks in batches by default, and this rule overrides that. Don't call `grill-me`, a wrapper for `grilling` that only the user can start. Otherwise follow [fallbacks.md](references/fallbacks.md#grilling).
- **Never commit, push or open a pull request.** A human does that. Don't offer to do it either.
- **The specs in `docs/` are the truth.** Every decision the user makes is written back into them.

## Steps

### 1. Check the required skills

Vishwakarma builds with five skills from `nofea/agent-skills`: `scaffold-project`, `readable-code`, `simple-software-design`, `system-architecture` and `software-testing`. Check that the host can load each one. For any that's missing, stop and print its install command, such as `npx skills add nofea/agent-skills@readable-code`, in the same scope (`-g` or not) as this skill.

`grilling` (from `mattpocock/skills`) and `code-review` come from elsewhere and are optional. So is Google's **elephant-goldfish-model** plugin (`egm`), which reviews specs. Note which ones are available, because the loop uses them when they are and [fallbacks.md](references/fallbacks.md) when they aren't. `egm`'s skills don't show up in the host's skill list, so check for the plugin itself (see [spec-review.md](references/spec-review.md#find-egm)). If `egm` is missing, tell the user once how to install it (see [spec-review.md](references/spec-review.md#without-egm)), then carry on without it.

### 2. Choose the mode and install the agent

Find the host in [hosts.md](references/hosts.md) and follow its row.

- **Subagent mode:** if the host can run a subagent **and** send that same subagent a follow-up message with its context kept, install [vishwakarma.agent.md](assets/vishwakarma.agent.md) using the [install steps](references/hosts.md#install-steps).
- **Main-session mode:** for every other host, or when installing fails, you run [build-loop.md](references/build-loop.md) yourself in this session. Skip steps 5 and 6 and ask the user questions directly.

Tell the user which mode you picked and why, in one line.

### 3. Make sure the specs exist

The project needs `docs/product.md`, `requirements.md`, `architecture.md`, `design.md`, `security.md` and `tasks.md`, in the shape `scaffold-project` makes. If any are missing, run `scaffold-project` first. In an existing repo it reverse-engineers the specs from the code.

### 4. Fill the gaps in the spec

Read every spec, then list what would block building:

- a milestone without a goal, or with no features or tasks under it
- a feature without EARS acceptance criteria (`FNNN-R1` and so on)
- a task that doesn't name its requirement IDs or how it's verified
- TODOs and open questions that the target milestones depend on
- contradictions between specs

Ask about them **one at a time**, most important first, each with a recommended answer. Write each answer into the right spec straight away. Then have the specs reviewed, as [spec-review.md](references/spec-review.md) describes: all of them if they were just created, otherwise the ones you changed. Settle every finding before going on. Then confirm the target with one question: which milestones to build (default: every milestone that isn't Done, in order).

### 5. Start Vishwakarma

Start the Vishwakarma subagent with a prompt whose **first line is exactly** `VISHWAKARMA-LAUNCHED`, followed by:

- the target milestones
- the project root
- which optional skills are available (`grilling`, `code-review`)
- the PR number or branch to review, if the user gave one

### 6. Relay questions

The subagent ends each turn with a block that starts with `QUESTION:`, `DONE` or `STALLED`.

- **`QUESTION:`** Show the user that single question, with its context, options and recommendation. Wait for the answer. Send the answer back to **the same** subagent, so it keeps its context. Don't start a new one, and don't answer for the user.
- **`SPEC-REVIEW:`** Run the review of the listed files yourself, as [spec-review.md](references/spec-review.md) describes, settling the findings with the user one question at a time. Then send the same subagent the spec files that changed and the decisions made.
- **`DONE`:** go to step 7.
- **`STALLED`:** show the user what's blocking, ask one question about how to proceed, and send the answer back.

If the host loses the subagent (it can't be reached any more), carry on in main-session mode from the state recorded in `docs/tasks.md`.

### 7. Report

Summarise in a few lines:
- the milestones built and the requirement IDs now covered by passing tests
- the result of `make check`
- the review findings fixed, and the decisions the user made
- anything left open

Remind the user that the changes are uncommitted and ready for them to review, commit and open a PR. Don't offer to do it.

## Spec review on request

When the user asks to review the specs, before a run, during one or after it, run [spec-review.md](references/spec-review.md) on the files they name, or on all of them. If a build is in progress, send the subagent the outcome as you would after a `SPEC-REVIEW:`.

## Starting the subagent directly

The subagent refuses to work without the `VISHWAKARMA-LAUNCHED` line, so `@vishwakarma` on its own only tells the user to run `/vishwakarma` or say "use Vishwakarma". That keeps steps 1 to 4 and the question relay from being skipped.
