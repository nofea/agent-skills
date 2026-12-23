# Spec review

Specs are reviewed by fresh eyes: a reviewer that sees only the spec files and the code they refer to, not the conversation that produced them. That catches assumptions the writer never wrote down. The preferred tool is Google's **elephant-goldfish-model** plugin (`egm`), and its review skill is `egm-review`.

The **launcher runs every spec review** in the main session. It can talk to the user and start the reviewers. In subagent mode, Vishwakarma asks for a review with a `SPEC-REVIEW:` block (see [build-loop.md](build-loop.md#ending-a-turn-subagent-mode)), and the launcher sends it the result.

## When

1. **After the specs are created or their gaps are filled,** before any code is written (launcher step 4). Review every spec file.
2. **At the end of a milestone,** if that milestone changed what a spec says. Ticking tasks or changing a status doesn't count. Review only the spec files whose content changed.
3. **When the user asks** for a spec review, at any time. Review the files they name, or all of them.

Never review after every single edit.

## Find egm

`egm-review` is marked so that only the user can start it. It isn't in the host's skill list, and Claude Code's Skill tool refuses it. That doesn't mean egm is missing. Look for the plugin's folder instead:

- **Claude Code:** run `claude plugin list --json` and find `egm@egm`. If it's there and enabled, its `installPath` is the plugin root.
- **Other hosts:** use the host's own plugin list, or ask the user where egm is installed.

If there's no enabled plugin, or you can't read `skills/egm-review/SKILL.md` under its root, go to [Without egm](#without-egm).

## How (with egm)

1. Make sure `.egm/` is in the project's `.gitignore`. Add it if it's missing, and tell the user.
2. Read `<plugin root>/skills/egm-review/SKILL.md` and follow it in this session. Don't call it with the Skill tool. Wherever egm's files say `${CLAUDE_PLUGIN_ROOT}`, use the plugin root you found. In Claude Code, start its reviewers as the plugin's own agents, such as `egm:egm-zoom-out`.
3. Do that once for each spec file to review, with these inputs:
   - `TargetFile`: the spec file, such as `docs/requirements.md`
   - `GoldfishContext`: the other spec files in `docs/`
   - `Step`: `uninterrupted`, so it writes its reports without stopping to ask, and never offers `egm-resolve`
   - `EGM artifact directory: .egm/<spec name>`, such as `.egm/requirements`, so reports stay out of `docs/` and one spec's reports don't overwrite another's
4. Use only `egm-review` (and `egm-review-loop` if the user asks). **Never** use `egm-draft`, `egm-brainstorm` or `egm-resolve` to write specs. They save designs under `docs/designs/`, and that breaks the one-of-each-spec rule. Changes go into the existing spec files.
5. Read each `consolidated_review_report.md` under `.egm/` and triage each finding.

## Triage

The same rules as for code review findings:

- **Obvious problem:** fix it in the spec straight away. A finding is obvious only if it is:
  - a contradiction between specs, or within one, where one side is clearly out of date
  - a broken link or ID, or a task naming a requirement that doesn't exist
  - an acceptance criterion that can't be tested as written, where the fix is clear from the rest of the spec
  - a gap that `security.md` or the security baseline already decides
- **Anything else** (missing requirements, scope, trade-offs, risks, wording that changes meaning): ask the user, **one finding per question**, with a recommendation. Write each decision into the right spec.
- **False positive:** note it with the reason, and change nothing.

Then tell Vishwakarma, in subagent mode, or yourself, in main-session mode, which spec files changed and what was decided. If a decision changes requirements in a milestone that's already Done, reopen that milestone.

## Without egm

If `egm` isn't installed, or the host can't start subagents (egm stops in that case), use [fallbacks.md](fallbacks.md#spec-review). Tell the user once per run that egm would give a stronger review, and how to install it. It's third-party code, so the user installs it. Never run these commands yourself. Install the whole plugin, never just its skills. In Claude Code:

```
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
```

For other hosts, see https://github.com/google/elephant-goldfish-model#install.
