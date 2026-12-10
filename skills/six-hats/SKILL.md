---
name: six-hats
description: Six Thinking Hats decision analysis (also "six hats", "六帽", "六顶思考帽", multi-perspective review). Use when the user wants a decision, plan, or idea examined from several separated angles (facts, gut feeling, benefits, risks, alternatives) and wants a synthesized view. Do not use for plain factual questions or single-angle requests.
---

# Six Thinking Hats (Parallel Thinking)

Based on Edward de Bono's Six Thinking Hats method. A hat is a **thinking mode**, not a character or a position. Hats work independently, never argue with each other, and are never "persuaded". The goal is a map of perspectives first, then convergence by the Blue hat.

Write all outputs in the user's language.

## Choosing the depth

- **Compact version**: use it when the question is small enough to answer in a few sentences. No subagents, no file. Only length and delivery change: every rule in steps 0-4 still applies (Blue opening, mode, the personal-topics rule, the stop rule, fact tags, hat discipline). Format:
  - White: facts with tags, and top 3 unknowns
  - Red: at most 3 sentences
  - Yellow: 2-3 benefits, each with its condition
  - Black: 3 likely failure causes with warning signals (5 in Risk mode)
  - Green: at least 3 alternatives (at least 6 in Creative mode)
  - Blue: agreement, disagreement, decision criteria, key assumptions, mode-specific ending, at most 3 next steps
- **Full version**: everything below. Use it for decisions that are costly, hard to reverse, or that the user explicitly wants analysed thoroughly.

If unsure which applies, say which one you chose and offer to switch.

## 0. Blue hat opens

1. Restate the focus question in one sentence. If it is too vague to analyse, ask exactly one clarifying question before continuing.
2. Pick a mode. If the user names a mode, use it. Otherwise infer it: wants a conclusion, Decision; asks what could go wrong or wants a review, Risk; wants options or ways forward, Creative. If unclear, use Decision. State the chosen mode in one line.

   | Mode | Use when | Differences |
   |---|---|---|
   | **Decision** | The user needs a conclusion | All hats at normal depth; Blue ends with a recommendation |
   | **Risk** | The user wants to find what could go wrong | Black expands to 5 failure causes; Blue ends with a ranked risk register, no single recommendation |
   | **Creative** | The user wants options or ways forward | Green expands to at least 6 alternatives; Blue clusters them and suggests which to test first |

3. **Personal topics.** If the topic is about the user's own life (job, money, relationships, health, time), the Red hat cannot be simulated. In the same message as any clarifying question, ask for the user's own gut reaction in one or two sentences. If they decline or skip it, write Red as "typical reactions people have to this situation" and tag it `[assumption]`. Never state what the user feels.
4. Output path (Full version only): use the path the user gave; otherwise `./six-hats/<topic-slug>-<YYYYMMDD-HHMM>.md`. Create the directory if needed. Never overwrite an existing file.
5. Ask at most two rounds of questions in total across the whole session (this step and the stop rule in step 1).

## 1. White hat: build the fact base

- If tools are available, gather facts first (read files, search the web). Use read-only actions only; do not modify anything.
- Output a fact list. Tag every item:
  - `[verified]`: comes from a tool result or from this conversation
  - `[user-stated]`: the user said it
  - `[assumption]`: anything else, including reasonable guesses about the user's situation or about the date and calendar
  - `[unknown]`: needed but not available
- End with the top 3 unknowns that matter most for this decision.
- No judgments, no recommendations. This list is the shared input for every other hat.
- **Stop rule.** If 3 or more critical unknowns can only be answered by the user, stop after White, ask those questions (at most 3), and continue once answered. Skip this if the user asked for a generic analysis or declines to answer; in that case continue and tag the dependent claims `[assumption]`.

## 2. Parallel pass: Red, Yellow, Black, Green

If a subagent tool is available, launch the four hats as independent subagents in one step. Each receives only the focus question, the mode, and the White fact base (plus the user's own gut reaction for Red, if given). Do not show any hat the output of another hat.

If no subagent tool is available, write the four hats one after another, each based only on the fact base and not referring to the others. Note in the file that isolation was not guaranteed (earlier hats remain in context).

Hat requirements (about 200 words each at most):

- **Red**: gut feelings and emotional reactions. At most 5 sentences. No justification, no argument. For personal topics, use only what the user said (see step 0.3).
- **Yellow**: value and benefits. State the conditions under which each benefit actually holds.
- **Black**: risks. Run a pre-mortem: assume it failed a year from now and list the 3 most likely causes (5 in Risk mode), each with an early warning signal. Mark each as fatal or mitigable.
- **Green**: at least 3 alternatives (at least 6 in Creative mode), always including "a smaller version" and "do nothing". Generate only; do not judge feasibility.

Discipline:

- If a hat drifts into another hat's job, cut the drifting part. Yellow does not raise objections, Black does not propose fixes, Green does not score options.
- Any hat other than White that relies on a fact, number, threshold, or date not in the fact base must label it `[assumption]`.

## 3. Optional second pass (at most once)

Run it only if Blue sees one of these:

- Black found a fatal risk with no known mitigation (any mode)
- Decision mode only: the option Blue is leaning towards came from Green and has not been checked against Black's top risks

Do not treat "Green's alternatives were not stress-tested" as a trigger by itself: hats are isolated in the parallel pass, so that is true of almost every run. If neither condition holds, skip the second pass.

Keep the "same hat, same time" rule. Examples: Green proposes mitigations for Black's top risks; Black reviews Green's alternatives. Hats do not rebut each other.

## 4. Blue hat synthesis

Required in every mode (one line each is enough):

- Points of agreement, and points of disagreement (do not smooth disagreements over)
- The criteria that should drive this decision
- Key assumptions and how to verify each

Mode-specific ending:

- **Decision**: recommended option, confidence level, and "what evidence would change my mind"
- **Risk**: ranked risk register, each risk with an owner or a check
- **Creative**: options clustered by approach, and which one to test first

Finish with next steps: at most 3, each one verifiable.

## 5. Write the file (Full version only)

Order: Blue synthesis, White, Red, Yellow, Black, Green (then the second pass, if run). Add a short header with the date, mode, and whether hats were isolated. Do not append a raw transcript that duplicates the content.

After writing, reply in chat with the file path and a summary of at most 5 lines.
