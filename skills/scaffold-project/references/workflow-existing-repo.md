# Existing repos

The goal is to add what's missing and keep what's there. Never delete anything. Never replace a working tool with our default. Never modify an existing file without approval.

## 1. Survey (read only)

Collect these facts before asking the user anything:

- **Languages and components:** manifests (`pyproject.toml`, `setup.py`, `requirements*.txt`, `package.json`, `go.mod`, `Cargo.toml`, `build.gradle*`, `pom.xml`, `*.csproj`/`*.sln`, `CMakeLists.txt`, `meson.build`) and where they sit. More than one manifest root means it's polyglot, so read [polyglot.md](polyglot.md). **Don't move existing components into `apps/`.** Keep their paths and list them in the root Makefile's `COMPONENTS`.
- **Game engine:** `project.godot` is Godot, `ProjectSettings/ProjectVersion.txt` is Unity, `*.uproject` is Unreal, `bevy` in `Cargo.toml` is Bevy, and `MonoGame.Framework` in a `*.csproj` is MonoGame. Read the [engine reference](project-types.md#game), and see [Game projects](#game-projects).
- **Existing tooling** (keep all of it):

  | Concern | Look for |
  | --- | --- |
  | Task runner | `Makefile`, `justfile`, `Taskfile.yml`, `package.json` scripts, `tox.ini`/`noxfile.py`, Gradle tasks |
  | Format/lint | ruff/black/flake8/pylint/mypy config, `.eslintrc*`/`eslint.config.*`/`biome.json`/`.prettierrc*`, `.golangci.*`, `rustfmt.toml`/`clippy.toml`, `.editorconfig`, `.clang-format`/`.clang-tidy`, spotless/checkstyle/ktlint |
  | Tests | the framework and test directories in use |
  | Hooks | `.pre-commit-config.yaml`, husky, lefthook |
  | CI | `.github/workflows/*`, `.gitlab-ci.yml`, others |
  | Dev environment | `devenv.nix`, `flake.nix`, `shell.nix`, `.devcontainer/`, `mise.toml`, `.tool-versions` |
  | Build profiles | CMake presets, `[profile.release]`, build types, `release` targets, compiler flags |
  | Release | release workflows, `goreleaser`, `fastlane`, `semantic-release`, signing config |
  | Security | gitleaks/trufflehog, semgrep/CodeQL, trivy/snyk, dependabot/renovate |
  | Docs | README, CONTRIBUTING, SECURITY, LICENSE, `docs/` |
  | API docs | `Doxyfile`, Sphinx, TypeDoc, Dokka, doc comment lint rules |
  | Agent docs | AGENTS.md, CLAUDE.md, `.cursor/rules`, `.github/copilot-instructions.md` |
  | Binary assets | `.gitattributes`, `.lfsconfig`, `.p4config`, and large files already in history |
  | Specs | `docs/*.md`, `specs/`, `docs/adr`, `.specify/`, RFCs, and any spec files split per milestone or feature |

- **Current state:** run the existing build/lint/test commands, if they're cheap and safe, so you know the baseline before changing anything. Don't run deploy scripts or anything that needs credentials.

## 2. Gap analysis

For each concern, choose one action:

| Situation | Action |
| --- | --- |
| Missing | **create** with our default |
| Present, different tool | **keep**. Wire it into the Makefile verbs. Don't add a competing tool (no ruff on a black+flake8 repo) |
| Present, partly covers it | **modify**: add the missing piece (e.g. a gitleaks hook in an existing pre-commit config) |
| Non-GitHub CI | **keep**. Offer to add the equivalent steps to it, and don't add GitHub Actions unless the user asks |
| Renovate instead of Dependabot | **keep**, and skip dependabot.yml |
| Another dev environment tool | **keep**. Offer devenv, and don't add it unless the user asks |
| CI with native setup steps | **keep**. Offer `ci/Containerfile` and the `ci-*` verbs as a proposed change |
| Existing build profiles | **keep**. Report gaps against [build-profiles.md](build-profiles.md), and offer missing flags as a proposed change |
| Existing `release` target that signs, uploads or tags | **keep**, report the clash, and ask. `make release` must only build |
| Existing release workflow | **keep**. Report gaps against [release-signing.md](release-signing.md). Don't add a competing `release.yml` |
| Existing task runner that isn't make | **create** a thin Makefile whose verbs call the existing runner (`lint: ; just lint`). Don't port the recipes |
| Existing Makefile | **modify**: add missing verbs only. Never rename or change existing targets. If a verb name is already used for something else, report the clash and ask |
| Existing CLAUDE.md, no AGENTS.md | Propose moving its content into AGENTS.md and making CLAUDE.md `@AGENTS.md`. **Ask first**, because it rewrites their file |
| Existing AGENTS.md | **modify**: add the missing sections (commands, spec workflow). Keep their wording |
| Existing README | **modify** only by adding missing sections (Development link, Security, License). Never rewrite their prose. If dev setup is mixed into README, offer to move it into CONTRIBUTING.md |
| No API docs tool, Doxygen language | **create** `Doxyfile` and the `docs` Makefile block, with `--report-only` in `{{docs_check_args}}`. See below |
| Existing `Doxyfile` | **keep**. Add `docs-check` using it, also with `--report-only`. Don't change their settings. If it sets `EXTRACT_ALL = YES` or `WARN_AS_ERROR`, tell the user the check won't behave as described |
| Another API docs tool (Sphinx, TypeDoc) | **keep** it as `docs`. Ask before adding `docs-check`, since it would add Doxygen alongside their tool |
| Other agent rule files | Leave them alone. Mention that AGENTS.md could become the single source |

### Game projects

- **Keep the engine version.** Never upgrade the project or re-import assets to fit the scaffold.
- **Don't run the engine's build or import on the baseline** unless the user agrees. They can take hours and rewrite generated files.
- **Git LFS:** if binaries sit outside LFS, report the largest ones and offer `.gitattributes` for new files only. Moving existing files means rewriting history, which is the user's decision.
- **Perforce or Plastic SCM:** **keep**. Don't add git files. The rest of this scaffold may not apply, so ask first.
- **Binary assets in reviews:** say which visual scripts you couldn't read, rather than implying they passed.

### Doc comment check

Existing code usually fails `make docs-check` straight away, so start it report-only. It then prints every problem but exits 0, which keeps CI green. To enforce the check, the user removes `--report-only` from the `docs-check` line in the Makefile. Tell them this in the hand-off, along with the current number of problems.

Check that `INPUT` and `EXCLUDE_PATTERNS` fit the repo's layout, including generated code and vendored folders. Report what the check finds, and don't add doc comments to existing code unless the user asks.

## 3. Change plan (must be approved)

Show it before writing anything:

```
CREATE  docs/product.md, requirements.md, architecture.md, design.md, security.md, tasks.md
CREATE  .github/workflows/security.yml        (existing ci.yml kept; security added as a separate workflow)
MODIFY  Makefile                              + security, security-*, check, doctor (existing targets untouched)
MODIFY  .pre-commit-config.yaml               + gitleaks hook
MODIFY  README.md                             + "Development" and "Security" sections
CREATE  Doxyfile, scripts/docs-check.sh       (report-only until you remove --report-only)
SKIP    .editorconfig                         (exists)
KEEP    black + flake8 + mypy                 (wired into `make lint`)
```

Then wait. Apply only what was approved. If CI exists, add security scanning as a **separate** `security.yml` workflow rather than editing their CI.

## Reverse-engineering specs

All specs go into the single project-wide files described in [specs.md](specs.md#one-file-per-spec-type), never one file or folder per feature or milestone.

1. **Map the product.** Read the README, entry points (CLI commands, routes, public API exports, UI routes), tests, and the git log subjects (`git log --oneline -200` is read-only, so it's allowed).
2. **Propose features.** One per user-visible capability, named from the user's point of view, in rough dependency order. Show the list as a table (`F001`, `F002`, …) with a one-line description and the main code paths. Ask the user to approve, merge, split or rename. For large codebases, also ask whether to spec everything now or the top N first and the rest as stubs (an index row and a summary only).
3. **Write the specs** for each approved feature, as sections in the shared files:
   - `requirements.md`: status `Implemented` in the feature index. EARS criteria (`FNNN-R1`…) describe **current behaviour**, derived from the code and tests. Mark criteria with no test coverage `(untested)`.
   - `design.md`: how it is actually built, with file paths and the interfaces involved.
   - `tasks.md`: no implementation tasks (it's already built). Under "Discovered while working", list the gaps you found: untested requirements, TODO/FIXME comments, apparent bugs, missing error handling, and security findings.
4. **Write `product.md`, `architecture.md` and `security.md`** from the code, marked `Status: Draft (reverse-engineered, needs review)`. Put shipped work in milestone `M0: Existing`, unless the git history or the user gives real milestones. Never invent users, goals, metrics or threats. Write `TODO:` where the code can't tell you.
5. **Merge split specs.** If the repo already has specs split per milestone, phase or feature, including an older `specs/` tree from this skill, the change plan merges them into the single files and keeps every ID, task and status. Old requirement IDs like `R3` in feature `003` become `F003-R3`, and tests that cite them get a note in the hand-off.

If the repo already has `docs/adr`, RFCs or Spec Kit files, link to them from `architecture.md` and don't duplicate their content.
