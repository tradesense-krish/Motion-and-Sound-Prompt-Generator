# BWAI Spicy and Spicy 2 — Prompt Enhance support clarification

**Recorded:** 2026-12-25  
**Source:** User-supplied reply from BWAI support.  
**Scope:** BWAI Spicy and BWAI Spicy 2 Prompt Enhance.  
**Evidence class:** SUPPORT-REPORTED. This is not public technical documentation, source-code inspection, or a generated-video experiment. Do not count it as a model test or add it to either experiment log.

## 1. What Prompt Enhance does

BWAI support says Prompt Enhance uses instructions written specifically for Spicy and Spicy 2. It works from three stated inputs:

1. The current starting image.
2. The user's prompt.
3. The selected clip length.

Support says it does **not** search a separate knowledge base. The reply does not disclose the internal implementation beyond that statement.

**Practical interpretation:** Treat Enhance as a model-specific prompt transformation conditioned on the current starting image, prompt and duration. Do not assume it automatically looks up our GitHub notes, earlier conversations, reusable movement snippets, saved Prompt Lists or a separate motion library. If a movement or constraint must be considered, put it explicitly into the current prompt. This is a workflow recommendation, not a claim about undisclosed internal implementation.

The starting image supplies the visual context; the prompt describes the requested choreography; the clip length constrains the available time. The enhanced result is still text that must be checked. Support does not promise that every direction, action, count or constraint will survive unchanged.

## 2. Motion-writing rules reported by support

For precise motion:

- Give every relevant person a distinct label grounded in the current image: clothing, screen position, posture or a visible feature. For example, “the person in the blue shirt at screen-left” and “the person in red at screen-right.” Recheck labels for every new starting image.
- Name the body part that moves. Prefer “raises their own right forearm” over an ambiguous “raises the arm.”
- Describe one clear movement per beat for each person. Multiple people may move during the same beat when each person's action is separately identified.
- Use **while** for actions happening at the same time.
- Use **then** for actions happening in sequence.
- Specify whose left or right is meant. Distinguish the actor's own anatomical left/right from the viewer's screen-left/screen-right. For example, “his own right forearm” identifies anatomy; “toward the left edge of the frame” identifies screen direction.
- Align the beat timeline to the actual selected clip length. Do not paste an eight-second timeline into a shorter generation.

A beat is a time interval within the same shot; it does not imply a camera cut.

## 3. Support's eight-second example

The following example is reproduced from the support reply as an illustration, not as a tested result:

> **0–3 s** — The person in blue slowly raises their right forearm, keeping their elbow at their side, while the person in red takes two steps toward the left edge of the frame.  
> **3–6 s** — The person in blue waves twice at the wrist. The person in red stands still.  
> **6–8 s** — Both lower their hands and face the camera. The camera stays fixed throughout.

Why this structure is useful:

- Labels help keep the two people distinct.
- Forearm and wrist are named instead of leaving “move” undefined.
- “While” makes the first pair of actions concurrent.
- The next time range separates the next movement from the first.
- The red-clothed person's stationary state is explicit during the second beat.
- The final beat states the endpoint and keeps the camera fixed.

## 4. Approximation limits and short-clip discipline

Support explicitly cautions that timing, joint angles and repetition counts are approximate.

- Treat time ranges as choreography guidance, not frame-accurate keyframes.
- Treat “two steps” or “waves twice” as requested approximate counts, not guaranteed exact counts.
- Do not rely on exact joint-angle values or uncalibrated degrees.
- Do not report exact timing, joint geometry or repetition compliance without reviewing the rendered clip.
- For a short clip, cut optional movements and keep the camera still when no camera move is required. This is support's practical recommendation, not a guarantee.

## 5. Pre-generation Enhance audit

Keep the original prompt and enhanced prompt as two separate records. Compare the actual text before generating.

1. **Actor labels:** Are the same people identified, with no swapped or merged characters?
2. **Body part:** Is the intended arm, hand, wrist, head, leg or other part still named?
3. **Direction:** Did left/right, toward/away, screen direction or the destination change?
4. **Beat order:** Are simultaneous actions still simultaneous? Did a sequential action move earlier or later?
5. **Action count:** Were actions added, removed, repeated or combined?
6. **Timing:** Does the beat structure still fit the selected clip length?
7. **Stationary parts/people:** Did Enhance introduce movement where the prompt required stillness?
8. **Camera:** Did it add zoom, pan, tilt, cuts or camera movement that was not requested?
9. **Extra choreography:** Did it invent gestures, expressions, steps, turns or other actions?

If directions change or extra actions appear, do not accept the rewrite blindly. Review it and decide whether to undo/retry or make a separate corrected prompt. For a controlled enhancer experiment, preserve the exact enhanced output and test it unchanged; record any correction as a separate prompt version.

## 6. How this connects to our reusable-movement study

**Reusable Individual Movement (RIM) is our internal working method, not a named BWAI feature.** A reusable movement note stores wording for an action; it is not a captured motion track, absolute coordinate path or automatic memory inside Prompt Enhance.

For reuse, keep the movement description compact and explicit: actor label, body part, current starting contact/orientation, direction, action, endpoint and any body parts that must remain still. Adapt it to the current starting image every time.

Example: if the person is now slightly farther back, write that the person moves a little farther backward **from their current position in the starting image**, then settles at the requested endpoint. Do not assume the model will return to the location from an earlier test or replay the exact spatial path of a previous generation. This is the safest prompt-writing interpretation of the stated image-conditioned workflow; the exact spatial behavior still needs a controlled video test.

The support reply does not establish that Enhance can retrieve RIM snippets, GitHub notes or previous movement prompts. Copy the chosen movement wording into the current prompt when it matters.

## 7. Prompt Lists are not a motion library (integration unverified)

The BetterWaifu website changelog describes Prompt Lists as saved lists of prompt variations that can be inserted with a #keyword and advanced in order or randomly; Turbo Run can queue multiple variations. The described creation flow uses tag autocomplete, bulk paste, or Character/Idea Library selections, and the interface permits one list per prompt.

That description does **not** establish that Prompt Lists record a person's movement, store a reusable motion trajectory, or are automatically searched by Prompt Enhance. It also does not confirm that free-form motion snippets are supported in every video prompt field. Treat Prompt Lists as a variation/batch feature unless a direct UI test proves more. A list of movement-text variants may be worth testing, but do not present it as a verified movement-preset feature.

## 8. Identity and appearance boundary

The support reply gives no guarantee of facial identity preservation, identity recovery after a face turns away, or appearance locking. A motion prompt can request that the same person's facial features, hairstyle, clothing and body proportions remain consistent, but that wording is not a proven fix. Inspect frames where the face is visible. When the face is fully hidden, identity continuity cannot be visually confirmed from that frame alone.

## 9. Model separation and evidence handling

The support reply explicitly covers Prompt Enhance for both Spicy and Spicy 2. That shared statement does not establish that the two video models have identical motion quality, prompt adherence, output behavior or generation limits.

- Record this once as shared support-reported guidance; do not count it as a Spicy or Spicy 2 generation.
- Keep Spicy and Spicy 2 generation evidence in their separate logs.
- Keep the earlier Spicy-only interface tooltip (“the start frame already defines the scene”) scoped to Spicy. This support reply does not extend that separate tooltip to Spicy 2.
- No success rate, quality improvement or causal claim follows from the support reply alone.

## 10. Practical short-clip pattern

For a short clip, use one main movement per person per beat, clear actor labels, explicit body parts, an unambiguous direction, and a simple endpoint. State what remains still. Use “while” only for truly simultaneous actions and “then” for sequential actions. Keep the camera fixed if no camera move is wanted. Add complexity only when the selected duration provides room.

This is an operational summary of support's advice, not a guaranteed provider rule.
