# six-hats

A Claude Code skill that runs Edward de Bono's **Six Thinking Hats** analysis on a decision, plan, or idea: facts, gut feeling, benefits, risks, and alternatives are examined separately, then synthesized by the Blue hat.

Invoke it with `/six-hats:six-hats`, or just ask for a "six hats" / "六顶思考帽" analysis.

## Features

- **Three modes**: Decision (ends with a recommendation), Risk (ends with a ranked risk register), Creative (ends with clustered options).
- **Two depths**: Compact (inline, no subagents, no file) and Full (parallel subagents, report written to a file).
- **Hat discipline**: hats are thinking modes, not positions. Red, Yellow, Black, and Green run in isolation from each other and only see the White-hat fact base.
- **Fact tags**: `[verified]`, `[user-stated]`, `[assumption]`, `[unknown]`.
- Replies in the user's language.

## Install

As a plugin from this repository:

```
/plugin marketplace add WHzhongyixin/six-hats
/plugin install six-hats@six-hats-marketplace
```

Or use the skill alone by copying it into your personal skills folder:

```
cp -r skills/six-hats ~/.claude/skills/six-hats
```

(Installed this way it is invoked as `/six-hats`, without the plugin namespace.)

> Plugin and marketplace manifest formats change over time. If install fails, check the current Claude Code plugin docs.

## Repository layout

```
.claude-plugin/
  plugin.json          plugin metadata
  marketplace.json     makes this repo installable as a marketplace
skills/six-hats/
  SKILL.md             the skill itself
tests/
  cases.md             manual regression prompts
CHANGELOG.md
```

## Output files

The Full version writes reports to `./six-hats/<topic-slug>-<YYYYMMDD-HHMM>.md` in the current working directory. This path is git-ignored in this repository.

## Testing

There is no automated test suite. Run the prompts in `tests/cases.md` in a fresh session after changing `SKILL.md` and compare the behavior with the expectations listed there.

## License

MIT
