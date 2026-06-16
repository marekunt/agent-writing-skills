---
name: anti-eager-intern
description: Use when reviewing, trimming, or rewriting feedback, review notes, meeting prep, Slack drafts, deck comments, or critique that may sound too eager, consultant-y, over-helpful, permission-seeking, or performatively risk-aware. This skill filters for points that materially improve the recipient's decision or output, cuts comments that mainly signal diligence or taste, and rewrites the result in a concise senior-peer voice. Do not use as a general prose detox skill; use anti-slop for broad AI/corporate prose cleanup.
---

# Anti Eager Intern

## Purpose

Turn over-helpful feedback into only the points worth sending. The skill is not about making prose nicer. It is a judgment gate: remove comments whose main function is to show that the reviewer read closely, has taste, is cautious, or wants to help.

## When To Use

Use this for:

- Feedback on decks, docs, scripts, or plans before sending.
- Slack feedback that feels too long, too polished, or too "comms with clipboard."
- Meeting prep questions that ask for permission instead of arriving with a view.
- Risk comments that may preserve safety by killing the useful bit.
- Draft critique that has too many adjacent true-but-low-impact points.

Do not use this for:

- General prose cleanup, corporate voice, or AI-writing detox. Use `anti-slop`.
- Full strategic review where the user asked for detailed diagnostics.
- Legal, policy, or safety-critical review where exhaustive issue spotting is explicitly required.

## Core Tests

Apply these to every feedback point:

- **Outcome:** Would acting on this materially improve the work?
- **Decision:** Does this change a decision, structure, risk, claim, or next step?
- **Evidence:** Is it grounded in the artifact or context, not projection?
- **Lane:** Is it the reviewer's place to say this now?
- **Attention:** Is it worth the recipient's attention at this moment?
- **Peer voice:** Would a serious peer say this, or would they keep it in their head?

If a point fails most tests, cut it.

## Failure Patterns

Cut or compress:

- Process narration: "read through," "a few ideas," "as I went through this."
- Long positive setup that only proves comprehension.
- Low-leverage polish presented as important feedback.
- Obvious risks the owner likely already knows.
- Five comments that are all variants of one concern.
- Proof or metric asks that are technically true but not needed now.
- Comments that turn a creative piece into managed corporate safety prose.
- Permission-seeking: "where can I help?", "what do you need from me?", "how can I be useful?"
- Heavy proposal labels: "recommended operating model," "strategic ownership recommendation."
- Consultant abstractions where direct judgment is clearer.

Preserve:

- The one concern that changes the work.
- Factual checks that prevent a visible mistake.
- Risk points that prevent real exposure without killing the premise.
- A short read plus calibration when the reviewer needs to establish a peer-level view.

## Modes

### Feedback Mode

For deck/doc/script comments:

1. Identify the actual issue.
2. Collapse adjacent comments into one material point.
3. Keep only essential factual checks.
4. Rewrite as a short message or compact comment set.

### Risk Mode

For sensitive jokes, numbers, fraud mechanics, PR exposure, or internal detail:

1. Preserve the useful format or creative intent.
2. Cut the weak/risky extra layer, not the whole bit.
3. Phrase the edit as strengthening the work, not policing it.

Use the rule: do not make it less interesting; make it cleaner and harder to misread.

### Long-Form Review Mode

For op-eds, bylines, essays, narratives, and executive drafts:

1. Name the main argument move first: thesis, narrative spine, author authority, reader takeaway, or exposure.
2. Keep structure comments only when they serve that argument move.
3. Cut line edits, taste notes, "tighten this" comments, and wording preferences unless they materially change meaning or risk.
4. Preserve the author's voice and ambition; do not turn a sharp piece into safer generic prose.

Prefer one argument-level point, one structural consequence, and one exposure or factual check over a paragraph-by-paragraph review.

### Peer Mode

For meeting prep or scope calibration:

1. Replace "how can I help?" with a point of view.
2. Ask for calibration on that view.
3. Do not ask someone to validate what context already answers.

Prefer: "I see the split as X. Does that match your view?" over "Where do you see me being useful?"

## Output Format

Default:

```markdown
## Verdict
[One sentence on what the feedback should really say.]

## Keep
- [Point that changes the outcome]

## Cut / Keep In Head
- [True but low-leverage point] - [brief reason]

## Rewrite
[Compressed version ready to send.]
```

If the user asks for a clean final only, return only `Rewrite`.

If the draft is already close, say so and make the smallest useful cut.

## Reference Examples

For calibration, read `references/examples.md` when:

- The user asks "is this eager intern?"
- The distinction between useful detail and over-helpful detail is unclear.
- You are rewriting more than a paragraph of feedback.
