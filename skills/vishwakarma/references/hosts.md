# Hosts

How Vishwakarma runs in each coding agent. **Subagent mode** needs two things: the host must load a custom subagent from a file, **and** the parent must be able to send a follow-up message to that same subagent with its context kept. That's how the launcher passes the user's answers back. Hosts missing either one use **main-session mode**: the launcher runs [build-loop.md](build-loop.md) itself.

Last checked: 2026-12. Re-check a host's docs before changing its row. Where something wasn't documented, it's marked "not documented", and the host is treated as not supporting it.

## Summary

| Host | Agent file (user / project) | Resume the same subagent | Mode |
| --- | --- | --- | --- |
| Claude Code | `~/.claude/agents/vishwakarma.md` / `.claude/agents/vishwakarma.md` | Yes: SendMessage to the agent's ID or name | **Subagent** |
| OpenCode | `~/.config/opencode/agents/vishwakarma.md` / `.opencode/agents/vishwakarma.md` | Not documented (children report again after "later rounds", with no message command named) | Main session |
| Codex CLI | `~/.codex/agents/vishwakarma.toml` / `.codex/agents/vishwakarma.toml` | Partly: you can steer a *running* subagent, but whether a finished one keeps its context isn't documented | Main session |
| Gemini CLI | `~/.gemini/agents/vishwakarma.md` / `.gemini/agents/vishwakarma.md` | Not documented | Main session |
| Cursor | `~/.cursor/agents/vishwakarma.md` / `.cursor/agents/vishwakarma.md` | Not documented | Main session |
| GitHub Copilot CLI | `~/.copilot/agents/vishwakarma.agent.md` / `.github/agents/vishwakarma.agent.md` | Not documented | Main session |
| Anything else | — | — | Main session |

In none of these hosts can a subagent ask the user a question itself (Claude Code removes `AskUserQuestion` from subagents, and Copilot blocks `ask_user`). That's why questions go through the launcher.

## Helpers

Whether Vishwakarma can start its [own helpers](build-loop.md#helpers):

- **Claude Code (subagent mode):** yes. By default a subagent can start subagents of its own, up to three levels below the main conversation (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`). Vishwakarma is level 1, so its helpers are level 2. Don't remove `Agent` from its tools.
- **Main-session hosts:** the launcher is the main session, so it starts helpers with the host's normal subagent feature, where there is one: OpenCode, Codex (only when you ask it to), Gemini CLI, Cursor and Copilot all have one. Gemini CLI subagents can't start further subagents, which fits the rule that helpers never start helpers.
- **No subagent support:** no helpers. Vishwakarma does all the work itself.

When a host's docs start describing how to resume a subagent, fill in its install fields below and switch its row to Subagent mode.

## How to tell the hosts apart

Use what you know about yourself first: your own product name and tool names. If you're unsure, look for the host's tool names: Claude Code has `Agent`/`SendMessage`, and Copilot has `ask_user`. If you still can't tell, use main-session mode.

## Install steps

Only for hosts in Subagent mode.

1. **Find this skill's folder.** It's the absolute path of the folder holding the `SKILL.md` you loaded. Call it `skill_dir`.
2. **Pick the scope.** If `skill_dir` is inside the current project, install at project level. Otherwise (for example `~/.claude/skills/`, `~/.agents/skills/`, or anywhere under the home folder outside the project), install at user level.
3. **Render the file.** Read [vishwakarma.agent.md](../assets/vishwakarma.agent.md). Replace every `{{skill_dir}}` with `skill_dir`, and `{{host_fields}}` with the host's fields below. Remove that line if there are none.
4. **Compare and write** at the agent-file path for that scope:
   - If no file is there, write it.
   - If a file is there with the same `vishwakarma-agent-version` marker and the same content, leave it.
   - If a file is there with the marker but different content (an older version or another `skill_dir`), overwrite it.
   - If a file is there **without** the marker, it belongs to the user. Don't touch it. Ask one question: overwrite it, or run in main-session mode this time.
5. **Tell the user** the path you wrote, or that it was already up to date.
6. **Check the host can see it.** If the host only loads agent files at startup and the new agent can't be started yet, run this time in main-session mode. Tell the user it'll use subagent mode after they restart.

## Host fields

### Claude Code

```yaml
model: inherit
```

Don't set `tools`, so the agent inherits every tool, Skill included, and can load the build skills. Don't preload skills with `skills:`: the loop loads each one when it's needed. Start the agent with the Agent tool (`subagent_type: vishwakarma`), and pass each answer back with `SendMessage` to the agent ID it returned. Users could call it directly with `@agent-vishwakarma`, but the agent refuses without the launcher's marker.

Cursor also reads `.claude/agents/`, so a project-level install shows up there too. It refuses there the same way when started without the marker.

### Reference only (main-session hosts today)

Use these when a host moves to subagent mode:

- **OpenCode:** Markdown with `description` and `mode: subagent`. The body is the prompt.
- **Codex CLI:** a TOML file with `name`, `description` and `developer_instructions` (the body goes in `developer_instructions`). Optional fields are `model` and `model_reasoning_effort`.
- **Gemini CLI:** Markdown with `name` and `description`. Optional: `kind: local`, `tools` (leave it out to inherit all), `model` (default inherit), `max_turns` (default 30; raise it for a build), `timeout_mins` (default 10; raise it). Subagents can't start other subagents.
- **Cursor:** Markdown with `name` and `description`. The CLI and Cloud Agents only read project agents.
- **Copilot CLI:** a `.agent.md` file with `description` (required), `name`, `tools: ["*"]` and `model`. Started with `/agent` or `copilot --agent vishwakarma`.

## Sources

- Claude Code: https://code.claude.com/docs/en/sub-agents
- OpenCode: https://opencode.ai/docs/agents/
- Codex: https://developers.openai.com/codex/subagents
- Gemini CLI: https://geminicli.com/docs/core/subagents
- Cursor: https://cursor.com/docs/subagents
- Copilot CLI: https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-custom-agents
