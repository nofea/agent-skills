# agent-skills

Reusable agent skills (Claude Code and other agents that support `SKILL.md`). You install them with the [Skills CLI](https://github.com/vercel-labs/skills).

## Install

```bash
npx skills add nofea/agent-skills                        # choose from all skills
npx skills add nofea/agent-skills@<skill-name>           # one skill
npx skills add nofea/agent-skills@<skill-name> -g -y     # global, no prompts
```

## Skills

| Skill | Description |
| --- | --- |
| [scaffold-project](skills/scaffold-project/SKILL.md) | Sets up a new or existing repo for spec-driven agentic coding, including game projects |
| [readable-code](skills/readable-code/SKILL.md) | Writes clean, human-readable code in any language, including game engine code |
| [simple-software-design](skills/simple-software-design/SKILL.md) | Keeps code structure simple and secure, with SOLID, DRY, KISS and current secure-coding standards in any language, including games |
| [system-architecture](skills/system-architecture/SKILL.md) | Designs, changes, reviews and explains secure systems, including games, using current security standards, and explains its reasoning as it goes |
| [software-testing](skills/software-testing/SKILL.md) | Writes and runs tests of every kind in any language, from unit to load tests, and reports bugs with their root cause and steps to reproduce |
| [vishwakarma](skills/vishwakarma/SKILL.md) | A builder agent that builds a project from its specs one milestone at a time, using the skills above, until the product matches the spec |

### scaffold-project

Gives a repo the same shape in any language, so humans and agents can build from specs. Install it, then ask your agent to scaffold, bootstrap or set up a project, or to add specs, linting, CI, security scanning or release signing to an existing repo.

```bash
npx skills add nofea/agent-skills@scaffold-project
```

What a scaffolded project gets:

- **Specs:** `docs/` holds one of each spec for the whole project: product (with milestones), requirements, architecture, design, security and tasks. Milestones and features add sections to these files, never new ones. Agents read them before coding and update them as they work.
- **Agent instructions:** `AGENTS.md` covers how to work in the repo, and `CLAUDE.md` imports it.
- **Language-appropriate layout:** folders and tool config for Python, TypeScript/Node, Go, Rust, Java/Kotlin, C#/.NET or C/C++, with a generic fallback for anything else. Projects can be a CLI, library, web service/API, web app, mobile app, desktop app or game.
- **Game projects:** Godot, Unity, Unreal, Bevy and MonoGame have their own setup, and other engines get a guided fallback. New projects also get Git LFS for binary assets. Godot, Bevy and MonoGame recipes were run end to end. The Unity and Unreal recipes haven't been run, so the agent marks them as unconfirmed.
- **Allman braces:** generated formatter configs use Allman in C, C++, C#, Java, PHP and Swift. Other languages keep their standard style.
- **Dev environment:** `devenv.nix` gives everyone the same tools, with `devenv.lock` pinning them. The one exception is the licensed Unity and Unreal editors, which stay on your machine.
- **CI/CD in containers:** `ci/Containerfile` holds CI's toolchain, so `make ci-check` runs the same under podman or Docker, locally and on the server. Linux releases are built there too, because a binary built in devenv can link to `/nix/store`. Unity and Unreal CI needs your own licence and a private image.
- **Makefile:** the same verbs in every language: `build`, `test`, `release`, `test-release`, `ci-check`, `ci-release`, `lint`, `fmt`, `security`, `check` and `doctor`.
- **Debug and release builds:** `build` and `test` use the debug profile, with sanitizers where the language has them. `release` and `test-release` use what ships, with compiler hardening for C/C++, and CI tests both. For games, `test-release` runs the shipped build headless as a smoke test.
- **Doc comment check:** `make docs` builds API docs and `make docs-check` fails on undocumented functions and types, using Doxygen. It covers Python, Java, C#, C/C++ and PHP, among others, but not Go, Rust, TypeScript or Kotlin. In existing repos it only reports until you turn it on.
- **Automation:** pre-commit hooks, GitHub Actions CI and Dependabot.
- **Security scanning:** gitleaks, semgrep, trivy and a dependency audit.
- **Signed releases (optional):** name your distribution targets, and a tag-triggered `release.yml` builds, signs and publishes behind an approval step. It covers package registries, containers, GitHub releases, mobile app stores, desktop stores with OS signing, and game stores (Steam, itch.io, Epic Games Store and GOG). Game store uploads stop before the public branch, so you make each build public yourself.
- **Docs:** `README.md` for users, `CONTRIBUTING.md` for developers, plus `SECURITY.md`, `LICENSE`, `.editorconfig` and `.gitignore`.

How it works:

1. It detects whether the repo is new, existing or polyglot.
2. It asks a few questions in one message: name, purpose, languages, project type, license, GitHub repo and distribution targets.
3. It shows a file plan and waits for your approval before writing anything.
4. It generates the files and specs. In an existing repo, it reverse-engineers the specs from the code.
5. It runs `make doctor` and `make check`, then reports the results and your next steps.

The skill never runs git commands that change state, so committing stays with you. It also asks before installing tools or overwriting existing files. Tools come from package managers or checksum-verified releases, never from a downloaded script, and you install Nix yourself. It never creates signing keys or publishes anything. It lists that setup for you instead.

### readable-code

Makes agents write code in one consistent, readable style. Once installed, it applies whenever your agent writes or edits code.

```bash
npx skills add nofea/agent-skills@readable-code
```

The rules:

- **Allman braces** in C, C++, C#, Java, PHP and Swift, with braces on every block. Other languages keep their standard style, because their formatters can't do Allman or, in Go, it doesn't compile.
- **Blank lines** around `if`/`else`, loops, `switch`/`match`, `try`/`catch` and similar blocks, in every language.
- **Doc comments** on every named function and type, in a Doxygen-style format or the language's own where Doxygen can't read it.
- **Inline comments** only where the logic is complex or the code can't explain itself.
- **Core guidelines** for each language, such as the C++ Core Guidelines, PEP 8, Effective Go and the GDScript style guide. The agent reads only the ones it needs.
- **Game engines:** the same rules apply in Unity, Unreal, Godot, Bevy and MonoGame, including doc comments on engine callbacks. Anything the engine's tooling requires, such as Unreal's type prefixes, comes first.

If a repo enforces its own style through a formatter, linter or CI check, that style wins and the agent tells you. Otherwise, new code uses these rules and small edits match the function around them. Unchanged code is left alone. The skill includes sample formatter configs, which are added to a repo only if you ask.

### simple-software-design

Makes agents design simple, elegant code structure in any language. Once installed, it applies whenever your agent writes or edits code, and when you ask it to review or audit a design. It covers functions, types, modules, and their boundaries and dependencies, and it follows secure-coding standards for your language. System-level decisions, such as adding a database or a service, go to [system-architecture](#system-architecture) if it's installed. Otherwise, the agent asks you first.

```bash
npx skills add nofea/agent-skills@simple-software-design
```

The rules:

- **Priority:** language requirements come first, then the security baseline, your repo's architecture docs, and SOLID, DRY and KISS, in that order.
- **Real needs only:** SOLID and DRY only win over a concrete problem in today's code. They never justify interfaces, layers or extension points for an imagined future.
- **DRY means knowledge:** two places that encode the same rule get merged straight away. Code that only looks alike stays separate.
- **Native idioms:** principles are applied through functions, modules, traits or protocols, with no classes added just to satisfy a principle.
- **Secure by design:** every change gets a short security check. Sensitive code and larger changes also get a lookup of current standards, such as OWASP and SEI CERT, from official sources only. Core controls can't be waived, and other practices need you to accept the specific risk.
- **Lifecycle:** code stays upgradable, production faults are diagnosed from logs and telemetry only, and developer-mode code can't reach production. These rules apply even if no standard covers them.
- **Games:** a project states a frame budget, and a profiler result that misses it justifies pooling, ECS or similar structure. Saves, mods and network messages count as untrusted input. Reviews say which visual scripts, such as Blueprints, weren't read.

How it works:

- **Small changes** follow the existing structure, with a quick check against the principles.
- **Larger changes** that add a module, boundary, dependency or pattern get a few lines on the structure and trade-off, and then the agent carries on. It stops to ask only about choices that are hard to reverse, such as a new external dependency or a public API.
- **Existing code** is improved only where the task touches it. Other problems are flagged and left unchanged.
- **Reviews** start by confirming what to review and include security. Findings are ordered by severity, with the location, principle or control, harm and simplest fix. The agent then offers to apply the ones you choose.

### system-architecture

Makes your agent a mentor-architect for whole systems. It recommends a design, explains the trade-offs in plain language, and leaves hard-to-reverse choices to you. Ask it to design, change, review or explain a system. It also activates when a coding task would add a data store, service, queue, production dependency or hosting change.

```bash
npx skills add nofea/agent-skills@system-architecture
```

The rules:

- **Simplest shape first:** each system type has a simple starting shape, and each addition needs a stated requirement, ideally with a number. Security components can instead trace to a named threat or an applicable control.
- **Secure by design:** it looks up current standards for the system, such as OWASP, NIST, ETSI and IEC 62443, from official sources only, builds a threat model, and applies a security baseline that outranks recorded decisions. Core controls can't be waived, and other controls need you to accept the specific risk.
- **Lifecycle:** every design plans for upgrades and patching, field debugging through logs and telemetry only, and a developer mode that can't reach production. These rules apply even if no standard covers them, and a stricter standard wins.
- **You confirm the system type:** the skill covers services and web apps, data and event systems, AI and agent systems, local software, games, and embedded devices with firmware and electronics. Anything else uses a generic guide. A system can combine types.
- **Decision level:** it decides what to use, but doesn't write infrastructure config. For electronics, it stops at block diagrams, power trees and part requirements, with no schematics or PCB layouts.
- **Games:** the server decides competitive play, shared economies and purchases, and casual co-op can stay peer-hosted. Kernel-level anti-cheat is a decision for you. Console guidance stays at public-level design advice, because console tools are under NDA.
- **Safety:** it flags physically dangerous or regulated systems, and work with mains voltage, lithium batteries or high current, as needing review by a qualified engineer. It also raises privacy, sector security standards and other legal duties, including children's privacy, paid random items, age ratings and seizure risk in games, but never confirms compliance. Check any named part against its datasheet.

How it works:

- **Design and Change** gather requirements, confirm the type and propose an overall shape. Hard-to-reverse decisions then come one at a time, and easy ones are listed. Change also adds a migration path. Nothing is written to the repo until you approve.
- **Review** reports risks in an existing system, including unneeded components, without changing anything.
- **Explain** describes how an existing system works, with a diagram and the likely reasoning, without changing anything.
- **Unknown numbers** are estimated with visible arithmetic and labelled as assumptions, with a note on what would trigger a revisit.
- **Decisions,** threat models, standards used and accepted risks go into `docs/architecture.md` and `docs/security.md` (one each for the whole project), or your repo's existing architecture doc or ADRs. If you have none, it offers to create one.

Explanations are on by default, including a short decision card for each hard-to-reverse choice. Say "skip the explanations" for terse output.

### software-testing

Makes agents write tests that can really fail, run them, and report honestly what happened. Once installed, it applies whenever your agent adds a feature, fixes a bug or refactors, and when you ask for tests, coverage, a bug reproduction or a load test.

```bash
npx skills add nofea/agent-skills@software-testing
```

What it covers:

- **Unit and integration tests** through public interfaces, using real dependencies where practical.
- **System functional tests** worked out from your spec, with a table showing which requirements are covered.
- **Regression tests:** one for every fixed bug, before-and-after comparisons, and flaky test diagnosis.
- **Database tests** on the real engine: queries, constraints, transactions, access rules and migrations.
- **End-to-end and UI tests** for a few critical journeys.
- **Property-based tests and fuzzing** for parsers, calculations and untrusted input.
- **Performance and load tests** against a stated target.

The rules:

- **Real results only:** a test counts as passing only if the agent ran it. A run that matched no tests isn't a pass.
- **The spec decides:** expected results come from the spec, not from what the code does today. If the spec is silent, the agent asks.
- **Tests are never weakened** to make them pass.
- **Bugs are reported, not fixed:** when a test exposes a bug in existing code, you get a full report with the evidence, root cause, steps to reproduce, impact and options for fixing it. You decide what happens next, or the agent that's using the skill does.
- **Safe targets:** tests never run against production or shared data, and load tests on anything that isn't local need your agreement.
- **Your tools:** it uses your project's framework and commands, and asks before adding a dependency.

### vishwakarma

Vishwakarma is a builder agent. It turns the specs in `docs/` into working software and repeats the development cycle until the product matches them. It builds with the other five skills in this repo, so install them too.

```bash
npx skills add nofea/agent-skills@vishwakarma
npx skills add nofea/agent-skills@scaffold-project
npx skills add nofea/agent-skills@readable-code
npx skills add nofea/agent-skills@simple-software-design
npx skills add nofea/agent-skills@system-architecture
npx skills add nofea/agent-skills@software-testing
```

Optional, for spec reviews: Google's [elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) plugin (`egm`). It's a plugin, so install the whole thing, not only its skills. In Claude Code:

```bash
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
```

Codex uses `codex plugin marketplace add google/elephant-goldfish-model` and then `codex plugin add egm@egm`. For other agents, see [egm's install docs](https://github.com/google/elephant-goldfish-model#install). egm needs a host that can start subagents. Without it, Vishwakarma uses a built-in fresh-eyes checklist.

**Start it** with `/vishwakarma` (for example `/vishwakarma M2`) where your agent supports skill commands, or by saying "use Vishwakarma", "build this from the spec" or "keep going until it matches the spec". Don't call the subagent directly (`@agent-vishwakarma`). It refuses without its launcher.

How it works:

1. **Checks** that the five required skills are installed, and prints the install command for any that are missing. It also uses `grilling` (from [mattpocock/skills](https://github.com/mattpocock/skills)) and `code-review` when they're installed, with written fallbacks when they aren't.
2. **Picks a mode.** Where the agent can resume a subagent with its context kept (today, Claude Code), it installs the Vishwakarma subagent in the same scope as the skill. Everywhere else, it runs the same build loop in your main session. [hosts.md](skills/vishwakarma/references/hosts.md) lists the hosts.
3. **Gets the specs ready.** If `docs/` specs are missing, it runs `scaffold-project`. Then it asks you about gaps (missing acceptance criteria, open questions, contradictions) **one question at a time**, with a recommended answer, and writes each answer into the specs.
4. **Reviews the specs with fresh eyes** using egm's `egm-review`: once after the specs are created or filled in, at the end of any milestone that changed what a spec says, and whenever you ask ("review the specs"). Reports go to `.egm/`, which is added to `.gitignore`. Clear problems such as contradictions and broken IDs are fixed, you're asked about the rest one question at a time, and decisions go into the existing `docs/` specs. It never makes new spec files.
5. **Builds one milestone per cycle:** design (`system-architecture`, `simple-software-design`), tests first for each acceptance criterion (`software-testing`), code (`readable-code`), `make check`, then a review of the uncommitted diff (and of a PR you name).
6. **Handles review findings.** It fixes obvious bugs on its own: a mismatch with the spec, a crash or wrong result, or a security flaw the specs already rule out. It asks you about everything else, one question at a time, and records each decision in `docs/`.
7. **Stops** only when every acceptance criterion has a passing test, `make check` is green, the review is clean and every task is ticked. After 3 cycles in a row with no progress, it stops and asks you how to proceed.

**Helpers:** when work is clearly separate, such as exploring a big codebase, looking something up, or tasks in the same milestone that touch different files, Vishwakarma can start up to 3 helper subagents, where the host allows it. Helpers never talk to you, never edit `docs/` and never commit. Vishwakarma checks their work and still runs `make check` and the review itself.

In subagent mode, the subagent can't talk to you directly. It pauses with one question, your main session asks you, and your answer goes back to the same subagent.

It **never commits, pushes or opens a pull request**. Everything is left uncommitted for you to review.

## Adding a skill

1. Run `./scripts/new-skill.sh my-skill`. This creates `skills/my-skill/SKILL.md` from `templates/SKILL.template.md`.
2. Edit the `description` (it decides when the skill triggers) and write the body.
3. Optional: add `references/`, `scripts/`, or `assets/` folders next to `SKILL.md`.
4. Add a row to the table above.
5. Test it locally: `npx skills add . --list`.

## Layout

```
skills/<name>/SKILL.md     # one folder per skill; frontmatter `name` must match the folder
templates/                 # starter files (not installable)
scripts/                   # repo tooling
```
