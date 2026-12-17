---
name: claude-upgrade-audit
description: Use when the Claude model or Claude Code itself changes (a new model, a Claude Code release, a plugin update), when a setup has never been audited against current Anthropic guidance, or before trusting a claim that a setup "follows best practices". Re-checks local instructions, hooks and settings against the vendor's guidance and changelog, and records each decision in a ledger.
---

# Claude upgrade audit

Local config drifts from vendor guidance silently: docs change without notice, plugins auto-update, Claude Code ships new hook events and settings, and instructions written for one model outlive it. Memory is not evidence. This skill re-checks from fetched sources every time and writes down what it decided.

Ledger: `~/.claude/CONFORMANCE.md`. It is the output, not a reference: never answer an audit question from it without re-running the audit or checking its `Last audited` date.

## Run it

### 0. Ask for `/doctor prompt-audit`

Claude Code's own `/doctor prompt-audit` reads CLAUDE.md files, skills, agents and commands for rules written for older models, stale paths and contradictions. It is the first pass on instruction text, and it is better at it than any pattern list. It is a slash command, so ask the user to run it, then rule on each finding (step 4). This skill covers what `/doctor` does not: release mechanics, the live system prompt, and a record of decisions.

### 1. Establish what model and version we are on

`claude --version`, plus `model` and `effortLevel` in `~/.claude/settings.json`. Guidance is model-specific: auditing against the wrong model's page is worse than not auditing.

### 2. Pick the scope from the trigger

| Trigger | Scope | Roughly |
|---|---|---|
| **Never audited** | Everything below. The biggest payoff: instructions written for older models (mandatory verification, standing review gates, delegate-by-default) usually make current models slower and more rigid | an hour |
| **Model change** | Fetch the model's prompting page and migration guide; re-check every standing instruction against them | an hour |
| **Claude Code version** | Mechanics scan (below) over every release since the ledger's version | minutes |
| **Plugin update** | Diff the plugin's skills and hooks against the audited version; if unchanged, record and stop | minutes |

The `conformance-check` SessionStart hook prints which trigger fired. Run the scope it names, not the full audit: a full pass on a patch bump trains everyone to ignore the hook.

### 3. Fetch and read

- **Guidance:** every URL in the ledger's source manifest, in one parallel block. A first audit has no manifest yet: start it from Anthropic's prompting best-practices page, the prompting page and migration guide for each model you run, the effort page, Claude Code's hooks, sub-agents and model-config docs, and the changelog. Fetch, do not snippet: a search summary of a guidance page is not the page. Then search the docs site for the model's name (`prompting-claude-<model>`, `<model> migration guide`), since an announcement does not always link its prompting page. Mark anything skipped as *not fetched*, with the date.
- **Changelog (mechanics scan):** read every line since the ledger's version, not a sample (`~/.claude/cache/changelog.md` or the upstream file). For a long range, a reader agent can list the candidate lines; the rulings stay with you. Look for: new or changed hook events, permission and bypass behavior, settings keys and defaults, env vars, compaction, skill and plugin loading, subagent model and effort. Each candidate line gets a row: what it changes here, and a verdict.
- **Overlap with what we built:** for every new built-in command, skill, plugin, workflow, setting or hook, ask whether a local skill, mod, hook or script already does that job. Default: retire ours and switch to the vendor release (DRIFT, with an action to retire). Keep ours only as an OVERRIDE whose row names what the vendor version lacks, and re-check it each pass.
- **Live system prompt:** compare this session's system prompt against what the last pass recorded. A section the harness stopped supplying can make a deleted local rule necessary again; a section it started supplying can make a local rule redundant.

### 4. Enumerate the local surface and classify

All of it, every pass: drift hides in whichever file you assumed was fine.

| Surface | Path |
|---|---|
| Global instructions | `~/.claude/CLAUDE.md` |
| Settings, hooks, env caps | `~/.claude/settings.json`, `settings.local.json` |
| Output style | `~/.claude/output-styles/` |
| Own skills and agents | `~/.claude/skills/`, `~/.claude/agents/` |
| Plugin skills and hooks (auto-update, so re-read) | `~/.claude/plugins/cache/**/` |
| Harness-injected text | the live system prompt |

Three verdicts, never two:

| Verdict | Means |
|---|---|
| CONFORM | local state matches, or the harness already supplies it |
| OVERRIDE | a deliberate deviation: **record the reason on the row** |
| DRIFT | an unintentional deviation: it gets an action id |

Collapsing OVERRIDE into DRIFT re-opens settled decisions every pass and trains you to ignore the report. Collapsing it the other way hides real drift behind "we meant that."

### 5. Write the ledger

Update the findings, the actions, the manifest's fetch marks and the ledger header (the staleness hook parses `Model audited`, `Model ids audited`, `Claude Code` and `Plugins audited`; keep `Last audited` current for readers), and append a row to the audit log. Report the delta out loud: what conforms, new drift, actions opened and closed. Then run the staleness hook by hand to confirm it is quiet.

## The goal is to need this less

Most of a first pass is removing scaffolding, not adding rules. Anthropic says the same: it cut Claude Code's own prompt for Opus 5 and Fable 5 by over 80% with no measurable loss on coding evals ("The new rules of context engineering for Claude 5 generation models", claude.dev, 2026-07-24). Every instruction that compensates for a model's behavior has to be re-checked at every model change, so a rule you can delete is worth more than a rule you can justify. The end state is a CLAUDE.md carrying only personal preference; then a model change needs little more than a mechanics scan.

## Traps

- **Guidance is versioned; treat undated advice as expired.** A post about the previous model is worse than nothing.
- **A point release gets its own reading.** One model's page can reverse its predecessor's advice.
- **Don't confuse the model's floor with your layer's ceiling.** Behavior you dislike may come from a local skill amplifying a default.
- **Skills that mandate a process are the usual drift source**, because they were written to fix an earlier model's weakness. Ask of each: which model's failure was this written against?
- **CLAUDE.md reaches subagents as a session-start snapshot.** Edits need a restart before dispatched agents see them.
- **Vendor guidance can contradict a skill you trust.** Cite both, say which is newer, and let the vendor page win unless the ledger records why not.
- **"Official marketplace" is distribution, not authorship.** Check `plugin.json` for the author and release date before treating a plugin as vendor guidance.
- **Gate every override on a version.** An override with no expiry becomes drift in the other direction once upstream fixes the problem; each audit re-checks whether the release that retires it has shipped.
