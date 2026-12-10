# BWAI Spicy — prompt style from the generation interface
Source: user-provided screenshot of the BWAI Spicy Prompt information tooltip, IMG_4894.jpeg, supplied 2026-12-08. Model identification supplied by the user. This is a transcription of the displayed interface guidance; not independently verified vendor documentation or a controlled test. It applies to Spicy only; no inference about Spicy 2.

## Exact visible wording

> The start frame already defines the scene.
> Focus your prompt on motion and sound.
>
> For talking heads, put dialogue in quotes
> and emotion in the line, e.g. "I can't believe
> it," voice breaking with emotion.
>
> Default language is Chinese, so specify
> language explicitly, e.g. "speaking English".

## Application to our prompts (derived workflow, not additional vendor claims)
- Treat the reference frame as the visual baseline. Identify the actor with a minimal distinctive anchor; do not redescribe the whole image.
- Prioritize requested motion and sound: action, direction, pace, endpoint, speech or other audio as appropriate.
- For requested talking-head dialogue, quote the exact spoken words, specify the emotional delivery alongside the dialogue, and state the desired spoken language explicitly. The interface says Chinese is the default.
- For silent or non-dialogue shots, do not introduce dialogue or a spoken language merely to fill a field.
- Respect the user's requested preservation block and camera constraints; avoid duplicative scene description or conflicting locks. The tooltip does not claim that any preservation instruction guarantees fidelity.
- Keep the original and enhancer output separate, generate the enhancer text unchanged during the user's experiment workflow, and evaluate actual results. Exact audio continuity is not established by this tooltip.
