---
name: codex-ppt-prompt
description: Apply the user's saved engineering PowerPoint content rules for slide decks, presentations, technical decks, review decks, and `.pptx` work. Use when Codex needs to create or revise a presentation and should enforce concise storytelling, one-message-per-slide structure, strong visual hierarchy, required speaker notes, and engineer-facing visuals instead of text-heavy slides.
---

# Codex PPT Prompt

Use this skill as the content-and-storytelling rule set for presentation work.

This skill complements visual/template skills. If another PPT skill provides layout assets or a default template, use both together: that skill controls the look, while this skill controls slide logic, note quality, and content density.

## Core Workflow

1. Build the deck around a narrative arc:
   Problem -> Analysis -> Insight -> Solution -> Conclusion.
2. Keep each slide focused on one message with a short headline.
3. Prefer diagrams, flows, architecture visuals, comparison tables, and state/data-flow views over dense bullets.
4. Add speaker notes for every slide, written like a real engineer presenting.
5. Check spacing, margins, and balance before delivery. Avoid crowded pages and overlapping elements.

## Content Rules

- Use clear slide headlines with at most 10 words.
- Limit slides to at most 5 bullets.
- Keep each bullet under 12 words.
- Avoid paragraph blocks in slide body text.
- Highlight the key message visually; do not bury it in support text.
- Remove repeated statements across slides.
- Avoid generic claims that are not tied to the artifact or review evidence.

## Speaker Notes

- Add notes for every slide.
- Target roughly 80 to 120 words per slide.
- Explain the slide naturally instead of reading bullets aloud.
- Preserve logical continuity from the previous slide to the next.
- Use a tone suitable for engineers and technical reviewers.

## Visual Rules

- Keep the visual system consistent and restrained.
- Use no more than 2 to 3 primary colors unless the existing template requires more.
- Prefer whitespace and grid alignment over squeezing in extra content.
- Replace bullet-only slides with visuals whenever possible.
- Every slide should have a clear suggested visual concept, even when generating an actual `.pptx`.

## Engineering Mode

Optimize for engineering audiences:

- Show system diagrams, data flow, state transitions, architecture partitions, and before-versus-after comparisons.
- Include problem definition, root cause, solution, and validation when the material supports it.
- Make quantitative claims explicit and tie them to repository evidence, reports, or scripts.

## Output Expectations

When the output is slide-outline text, structure each slide as:

1. Title
2. Key Message
3. Bullet Points
4. Suggested Visual
5. Speaker Notes

When the output is an actual `.pptx`:

- Keep the layout editable.
- Preserve clean margins and non-overlapping placement.
- Maintain visual balance across the deck.
- Ensure the final deck still reflects all rules above, even if the exact number of slides changes.

## References

- Read [references/prompt-source.md](references/prompt-source.md) if you need the original saved prompt text.
