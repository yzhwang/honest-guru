# honest-guru — Codex-compatible skill

This branch (`codex`) packages the **honest-guru** adversarial-review persona as a
[Codex](https://developers.openai.com/codex)-native skill. The persona prose in
`SKILL.md` is identical to the Claude Code version on `main` — only the
platform-specific touch points (activation wording, install path) differ, because
honest-guru is pure persona guidance with no tool calls, subagent dispatch, or
instructions-file references to port.

## Install

A Codex user-level skill is a subdirectory containing a `SKILL.md` with `name`
and `description` frontmatter. Drop this skill into either location:

- `$CODEX_HOME/skills/honest-guru/` (default `~/.codex/skills/honest-guru/`)
- `~/.agents/skills/honest-guru/` (cross-runtime path shared with Copilot CLI / Gemini CLI)

```bash
# clone/copy this branch's SKILL.md into the Codex skills directory
mkdir -p ~/.codex/skills/honest-guru
cp SKILL.md ~/.codex/skills/honest-guru/SKILL.md
```

(Symlinking the directory works too, e.g. `ln -s "$PWD" ~/.codex/skills/honest-guru`.)

## Activation

Codex loads skills natively — there is no `/slash` registration step. Codex reads
each skill's `description` frontmatter and activates the full `SKILL.md` when the
task matches. honest-guru triggers when you ask for evaluation, critique, "the
strongest counter," "what's wrong with this," or invoke it by name. See the
**Activation guidance** section in `SKILL.md` for when it should and should not
engage.

## Notes for Codex

- This `AGENTS.md` is also Codex's project instructions file; Codex auto-reads it
  at the repo root. Keep it as install/usage docs.
- No `[features] multi_agent` or other Codex config is required — honest-guru does
  not dispatch subagents or call tools. It changes how Codex *responds*, not what
  it *runs*.
- The `main` branch holds the Claude Code variant of the same skill.
