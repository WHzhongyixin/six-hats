# six-hats

An agent skill for **Six Thinking Hats** decision analysis (Edward de Bono): the same
decision, plan, or idea examined from five separated angles — facts, gut feeling,
benefits, risks, alternatives — then synthesised by the Blue hat.

The hat is a *thinking mode*, not a character. Hats work in isolation and never argue
with or persuade each other, which is what keeps the analysis from collapsing into
pro/con ping-pong.

Two depths:

- **Compact** — for questions small enough to answer in a few sentences.
- **Full** — parallel subagents per hat, optional second pass, and a Markdown file
  written to `./six-hats/<topic-slug>-<YYYYMMDD-HHMM>.md`.

Three modes: **Decision** (ends with a recommendation), **Risk** (ends with a ranked
risk register), **Creative** (ends with clustered options to test).

## Install

Copy `SKILL.md` into your skills directory:

```bash
mkdir -p ~/.claude/skills/six-hats
curl -fsSL https://raw.githubusercontent.com/WHzhongyixin/six-hats/main/SKILL.md \
  -o ~/.claude/skills/six-hats/SKILL.md
```

Any agent that loads `SKILL.md` from a skills folder works the same way — the front
matter `name` / `description` drive when it gets triggered.

## Use

Ask for a decision to be examined from several angles, e.g. *"用六顶思考帽帮我权衡一下要不要
换工作"* or *"six hats: should we migrate this service to Postgres?"*.

## Credits

The method is Edward de Bono's *Six Thinking Hats* (1985). This file is an
implementation prompt for agent use, not a reproduction of the book.