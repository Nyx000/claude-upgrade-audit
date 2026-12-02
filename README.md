# claude-upgrade-audit

A Claude Code skill to run when the model or Claude Code itself changes. It re-checks your instructions, hooks and settings against Anthropic's current guidance and the release changelog, and records each decision in a ledger so the next audit starts from decisions instead of from zero.

## Why

Instructions written for one model outlive it. Rules that helped earlier models (mandatory verification steps, standing review gates, delegate by default) tend to make current ones slower and more rigid, and Anthropic's own guidance now says to remove them. Meanwhile each Claude Code release adds hook events, settings and defaults that can quietly change what your config does.

The payoff is uneven, and that is the point of running it on demand. A setup that has never been audited usually has a lot to delete. A setup that has been cleaned gets small passes: a few changelog lines that matter, a decision recorded, done.

## What `/doctor` covers and what this adds

Claude Code's built-in `/doctor prompt-audit` reads CLAUDE.md files, skills, agents and commands for patterns written for older models, stale paths and contradictions. Use it; the skill starts by asking you to run it. This skill covers what that command does not:

- **Release mechanics.** Every changelog line since your last audit, read against your hooks, permission rules, settings and env vars.
- **The live system prompt.** What the harness started or stopped supplying, which can make a local rule redundant or necessary again.
- **A decision ledger.** Each finding gets one of three verdicts: CONFORM, OVERRIDE (a deliberate deviation, with the reason recorded) or DRIFT (an action to take). Recording overrides is what stops a later audit from reopening settled choices.

## A worked example

Claude Code 2.1.332 added a `PreSkillShellCommand` hook event. Its docs say `PreToolUse` "doesn't fire for injected commands", the shell commands a skill runs as it loads. On a machine whose push gate was a `PreToolUse` hook on Bash and PowerShell, that meant a skill's inline shell could push without passing the gate. The mechanics scan flagged the line; registering the same gate script on the new event closed it, and a throwaway skill with an inline push confirmed the block. `/doctor` would not see this: nothing in the instruction text was wrong.

## Install

Clone it into your skills directory:

```
git clone https://github.com/Nyx000/claude-upgrade-audit.git ~/.claude/skills/claude-upgrade-audit
```

Optionally register the staleness hook under `SessionStart` with a `startup` matcher (`hooks/conformance-check.ps1` on Windows, `hooks/conformance-check.sh` elsewhere). It prints one line when the Claude Code version, a plugin version or the model has moved past what the ledger records, naming the scope of audit that change needs, and nothing otherwise. On Windows, in `~/.claude/settings.json`:

```json
"hooks": {
  "SessionStart": [
    {
      "matcher": "startup",
      "hooks": [
        {
          "type": "command",
          "command": "powershell",
          "args": ["-NoProfile", "-ExecutionPolicy", "Bypass", "-File", "C:\\Users\\<you>\\.claude\\skills\\claude-upgrade-audit\\hooks\\conformance-check.ps1"],
          "timeout": 15
        }
      ]
    }
  ]
}
```

On macOS and Linux, use `"command": "\"$HOME/.claude/skills/claude-upgrade-audit/hooks/conformance-check.sh\""` with no `args`.

The hook reads the ledger at `~/.claude/CONFORMANCE.md` (or `CONFORMANCE-<hostname>.md`). Start one with this header; the skill keeps it current. List model ids exactly as Claude Code reports them, including any `[1m]` suffix, or the hook nudges on every session:

```markdown
# Upgrade audit ledger

- **Model audited:** Claude Opus 5.5
- **Model ids audited:** `claude-opus-5-5`, `claude-opus-5-5[1m]`, `opus`, `opus[1m]`
- **Claude Code:** 2.1.334
- **Plugins audited:** pyright-lsp 1.0.0, typescript-lsp 1.0.0
- **Last audited:** 2026-12-01

## Source manifest

| Source | URL |
|---|---|
```

Then ask Claude to run the `claude-upgrade-audit` skill.

## Scope, honestly

This is a procedure, not an analyzer. The judgment calls are the model's and yours; the skill makes sure the right sources get read and the decisions get written down. An earlier version also shipped a pattern scanner and injected per-model guidance into every session. Both were removed: `/doctor prompt-audit` does the scanning better, and the injection cost context in every session to restate guidance the harness mostly supplies.

## License

MIT
