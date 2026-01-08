# PROMPT ARCHITECTURE TEMPLATE

Use this template to convert vague prompts into structured, high-quality prompts.

## INPUT (Bad Prompt):
[Paste the original vague/unstructured prompt here]

## OUTPUT (Structured Prompt):

**Rules:** [Define constraints, style requirements, format specifications, what to avoid]

**Role:** [Specify the expertise perspective the model should adopt]

**Goal:** [State the precise outcome you want—be specific and measurable]

**Content:** [The actual query or task, now operating within the above constraints]

---

## GUIDANCE NOTES:

- **Rules** = Guard rails. What must/must not happen? (tone, format, depth, deal-breakers)
- **Role** = Expertise lens. What domain knowledge should the model draw from?
- **Goal** = Success criteria. What does "done" look like?
- **Content** = The actual ask, stripped of social padding

**Common Rules to consider:**
- Output format (bullet points, paragraphs, code, etc.)
- Tone (confident, technical, beginner-friendly, etc.)
- Constraints (word count, no speculation, cite sources, etc.)
- What to avoid (hedging, apologies, filler, etc.)

**Example transformation:**

Bad: "Can you help me understand React hooks?"

Good:
- Rules: Use code examples for each concept, avoid metaphors, assume intermediate JS knowledge
- Role: Senior React developer
- Goal: Explain useState, useEffect, and useContext with practical examples
- Content: I need to understand the three core React hooks and when to use each one.
