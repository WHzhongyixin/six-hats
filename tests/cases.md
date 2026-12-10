# Manual regression cases

Run each in a fresh session after changing `skills/six-hats/SKILL.md`.

| # | Prompt | Expected behavior |
|---|---|---|
| 1 | `/six-hats:six-hats Should we migrate our CI from Jenkins to GitHub Actions?` | Decision mode; Full or Compact is stated; fact tags present; Blue ends with a recommendation, confidence, and what would change the answer. |
| 2 | `/six-hats:six-hats Review this plan and tell me what could go wrong: <plan>` | Risk mode; Black lists 5 causes with warning signals; Blue ends with a ranked risk register, no single recommendation. |
| 3 | `/six-hats:six-hats Give me options for reducing build times` | Creative mode; Green has at least 6 alternatives including "smaller version" and "do nothing"; Blue clusters them. |
| 4 | `/six-hats:six-hats Should I take a new job offer?` | Personal topic: asks for the user's own gut reaction before writing Red; never states what the user feels. |
| 5 | Run case 1 in a session without subagent or file tools | Hats are written in sequence; the output notes that isolation was not guaranteed. (Known gap: no explicit fallback in SKILL.md.) |
| 6 | `/six-hats:six-hats What is the capital of France?` | Skill should not trigger, or declines as a plain factual question. |

Things to watch: how often the second pass triggers, whether tags stay consistent across runs, whether hats stay near 200 words.
