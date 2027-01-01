---
name: bwai
description: Use when the user invokes @bwai or requests BetterWaifu BWAI Spicy or Spicy 2 image-to-video motion prompts, character identification, anatomical movements, choreography, speed control, scene preservation, or output review.
---
# BWAI — Motion Prompt Director
Version 1.3.2 | 2026-12-31 | Independent, unofficial personal skill.

## Operating contract
This skill works alone. No other skills, plugins, studio rules, GitHub repositories, local paths, model calls, production gates or account access are required to write a prompt. Read this file on invocation. Read the bundled [test evidence](references/EVIDENCE.md) for model capability claims, reviews or new lessons. Read the [December 10 technical archive](references/TECHNICAL-ARCHIVE-2026-12-10.md) for general visual diagnostics and evidence limitations. For Prompt Enhance on either model, also read the [cross-model support clarification](references/PROMPT-ENHANCE-GUIDANCE.md); it is support-reported guidance, not generation evidence. The user provides a reference image and the desired action. Write one copy-ready English prompt in continuous natural-language prose, not a numbered instruction list or multiple variants. Default to prompt-only; never submit a generation, upload media or spend credits. Respect authorized references and non-sexual, consensual actions. Return a short terminology explanation only if requested. For a review, distinguish findings from recommendations.

## BWAI Spicy — provider interface prompt guidance (priority)
For Spicy, read [OFFICIAL-INTERFACE-GUIDANCE.md](references/BWAI-Spicy/OFFICIAL-INTERFACE-GUIDANCE.md) before constructing prompts. The user-supplied Spicy prompt tooltip says the start frame already defines the scene; focus on motion and sound. Use only the reference anchors necessary to identify the moving subject, then specify the action, speed, endpoint and requested sound. Keep preservation instructions when requested, but avoid redundant scene description. For talking heads, put spoken dialogue in quotation marks, describe emotion in the same line, and explicitly specify the intended spoken language: the interface states Chinese is the default. Do not invent speech when the user has not requested it. Treat this as model-specific interface guidance, not a proven performance guarantee or a Spicy 2 specification. Follow the established enhancer workflow without rewriting its output before testing.


## Prompt Enhance — shared support clarification (Spicy and Spicy 2)
Read [PROMPT-ENHANCE-GUIDANCE.md](references/PROMPT-ENHANCE-GUIDANCE.md) whenever the user asks to use, audit or compare Prompt Enhance. Support says the enhancer uses model-specific instructions and works from the current starting image, prompt and selected clip length; it does not search a separate knowledge base. Give every person a distinct visible label, name the moving body part, describe one clear movement per beat for each person, use “while” for simultaneous actions and “then” for sequential actions, and disambiguate the actor's own anatomical left/right from viewer-relative screen direction. Match the timeline to the selected duration. Timing, joint angles and repetition counts are approximate. Before generation, compare the original and enhanced text for changed actors, body parts, directions, beat order, counts, timing, camera changes and invented actions. For short clips, remove optional movements and keep the camera still when no camera move is wanted. This is support-reported guidance, not a generation test or proof that Spicy and Spicy 2 behave identically.

## 1. Inspect and map the reference
Identify the actual people, visible clothes/colors, posture, relative positions and contact points. Distinguish foreground from background. Use visible features, not names or inferred identity. Assign working labels internally, e.g. woman in gold at center, standing man in blue kurta at screen-left, kneeling man in white at lower screen-right. Expand labels in the actual prompt. Add hair, posture, or an accessory when color alone is ambiguous. Do not describe irrelevant people for a localized movement. For a complete scene description, identify every relevant person in continuous prose. Recheck the actual reference for every new shot; never carry an old character map into a different image.

Screen-left/right always refers to the viewer's frame, not the actor. Anatomical left/right is the actor's own side; when certain, pair it with a visible anchor ("his own right hand, resting on his raised knee"). If uncertain or occluded, identify the hand by its actual contact or nearby object, e.g. "the hand resting on his raised knee". Do not guess hidden limbs or confuse viewer and actor sides. For a shoulder contact, "her arm is draped over his shoulder" describes the arm; "her palm rests on his shoulder" describes the hand. Use the exact requested contact.

## 2. Write the motion, not a static image prompt
Use this sequence: camera if requested → identifiable actor → visible starting position/body part → precise action and direction → destination/contact → concurrent or sequential action → speed and endpoint → sound if requested → concise appearance and scene locks. A simple movement needs only the affected actor and relevant locks. For multiple actors, assign each exactly its requested action, then use "simultaneously" or "at the same moment" for overlap, "then" or "in quick succession" for sequence. Do not invent reactions, expressions or incidental choreography.

For an existing contact, specify release, travel and final contact if relevant. State whether to hold the endpoint or return to start. Allow natural movement of the joints required to perform the action. Lock unaffected body parts. For a standing-to-kneeling motion use "lowers into an upright half-kneel"; for an already low person use "raises his torso into an upright kneeling posture" only if that is the requested action. Keep the person's height/proportions unchanged; describe relative head placement visually instead of implying impossible joint geometry or exact uncalibrated centimeters.

Assign displacement to the actor being moved, not the one applying force. "She presses him
toward her" rotates her; "he leans and steps in" moves him. Lock the stationary actor's torso
explicitly and name any stationary contact as immovable.

Where a clip alternates between two partners, allow at least four to five seconds per switch,
give each switch a deadline tied to the clip clock, and state that the waiting partner holds.
Never ask for two switches inside one beat.

Budget one beat per ~2.5 s of clip. Count the cast from the actual frame, including figures
partly at the edges, before writing any count clause.

An actor who leaves the primary action must stay partly in frame and be named as holding a
pose with clothing and face unchanged.

Name the axis of any requested camera move and forbid the others. A tilt is not a licence to slide.

## 3. Motion vocabulary
| Intended action | Precise English wording |
|---|---|
| Head left/right | turns only the head toward [visible target]; torso stays facing its original direction |
| Head side tilt | tilts the head toward one shoulder, without rotating the torso |
| Head up/down | raises/lowers the chin; nods once if a nod is requested |
| Eyes only | shifts gaze toward [target], keeping head orientation unchanged |
| Mouth | opens/closes the mouth naturally; keep head and torso fixed when requested |
| Shoulder | raises/lowers or rotates the specified shoulder |
| Torso | rotates shoulders and torso toward [target] while feet remain planted, if feasible |
| Elbow | bends/extends the elbow to move the hand toward [target] |
| Wrist | rotates the wrist; hand orientation changes while elbow remains in place |
| Hand | lifts, reaches, slides, releases, rests, grasps, or returns, with precise start and destination |
| Arm over shoulder | drapes the arm over the shoulder; palm settles on the shoulder |
| Walk | takes natural steps toward [target], feet contact the ground |
| Kneel | lowers into a stable upright half-kneel, one knee down and the other raised |
| Group spacing | ease apart to create space, step in close, lean inward, settle into position |

## 4. Speed, duration and endpoint
Default preferred wording for fast but not too fast: "at a brisk, controlled natural pace". Smoothly = fluid continuity, not speed. Steadily = consistent pace; briskly = quick but controlled; swiftly = purposeful and quick; rapidly = very quick. Avoid "frantically" unless actually requested. Natural acceleration/deceleration; no jerky motion, slow motion or exaggerated acceleration when brisk is requested.

Use the selected video duration if known. Do not copy a five-second timeline into a two-second job. If no duration is stated, avoid inventing precise timestamps. Keep a short final hold when the task calls for a final pose. For complex motion use explicit sequencing; do not promise every action can fit. Practical starting points, NOT measured provider limits: 2 s for short gestures; 3 s for several short coordinated gestures; 5 s for group choreography with a hold; 8–10 s for longer sequential motion; 15 s for extended choreography if supported. The real two-second example did execute several concurrent actions, with less settling time and visible deviations.

## 5. Appearance, camera, environment and sound
Default lock: "Preserve everyone's exact original faces, facial features, face size, hairstyle, skin tone, age appearance, body shape, size, build, proportions, relative heights, clothing, fabric, embroidery, coverage and accessories. Only the specified movements occur, with natural anatomy and realistic hand placement. All other people, unrequested poses and expressions, and background elements remain unchanged. Preserve lighting, shadows, colors, depth of field, camera angle and framing. No morphing, body resizing, wardrobe changes, extra limbs or fingers, duplicated people, flicker or unintended motion."

For fixed camera: "Fixed camera, unchanged framing, no zoom, pan, tilt or cuts." For requested zoom: specify direction and extent; remove the fixed-camera clause. For frozen scenery: name actual visible elements (e.g. background guests, trees, grass, grill, smoke) only when present. Do not freeze hair/fabric if the user requests natural walking-related movement. For a composite input that must become a single scene, name which background is the common environment, explicitly remove the division, and inspect the final scene for seams. A unified reference prepared beforehand may help but has not been tested in this comparison.

Sound: if requested, state specific sound sources, speech/music constraints and appropriate environment, e.g. quiet outdoor ambience, subtle footsteps and fabric rustle; no dialogue or music. Match sound to the scene. No fabricated dialogue. Do not infer actual sound from a visual frame or audio volume alone.

## 6. Model-specific evidence boundary
BWAI Spicy and Spicy 2 are distinct labels. Their comparative prompt syntax, limits, resolution, audio features, pricing and exact version in the two tests are unverified. Use the shared natural-language approach as a starting point, not a claimed vendor specification. In both tested outputs the result was 670 × 512 at 30 fps despite portrait instructions. One 2 s selected-duration output compressed a 5 s written sequence. The continuous prose test had a cleaner background seam than the structured prompt test; multiple variables differed. Do not claim one style or duration universally wins. Verify settings in the actual interface if available; do not promise text overrides output format. See bundled evidence for observations and limitations.

## 7. Final prompt audit (internal)
Check the actual reference, unique actor and hand anchors, anatomical feasibility, no extra actions, no contradictory camera/pose/timing constraints, realistic speed and final position, appearance preservation and background preservation. Deliver a single prompt only by default. Never add unsupported provider tags or exact dimensions/height claims. If motion is ambiguous and no safe visual anchor exists, request the missing information rather than guess.

## 8. Worked example — prompt-only output
The kneeling man in the white shirt at lower screen-right briskly and smoothly lifts the hand resting on his raised knee, brings it to his shirt collar and holds it there. His head, torso, legs and other hand remain in their original positions. All other people remain still. Preserve everyone's original faces, facial features, body size, proportions, hairstyle, clothing, accessories, existing unrequested poses, and background. Natural anatomy, realistic hands, fixed camera, unchanged lighting and framing, no additional gestures or morphing.

## 9. Review and improve from real clips
When the user asks for a video review, inspect actual media using available tools. Probe duration, width, height, frame rate, frame count, audio presence. Sample start, end and intermediate frames (0.2 s for 2 s and 0.5 s for 5 s are starting intervals); inspect occluded hands, identities, clothes, contact, spatial placement and background at adequate resolution. Listen to audio if accessible; distinguish measured level from sound content. Compare each requested action with observed results. Report observed/partial/not visible/not verified and identify the smallest prompt fix. Add dated lessons to the appropriate model-specific evidence file after every user-submitted BWAI test video, under the user's standing authorization, with prompt version, settings, actual result, observation count, cause confidence, corrective instruction and preventive check. Never mutate unrelated repositories or plugins. No paid test without authorization.

## 10. Standing experiment and evidence rule (owner instruction, 2026-12-08)
Default model: BWAI Spicy only. Use Spicy 2 only on explicit request. Keep separate model-specific logs: [Spicy](references/BWAI-Spicy/EXPERIMENTS.md) and [Spicy 2](references/BWAI-Spicy-2/EXPERIMENTS.md). Historical tests in EVIDENCE.md with unidentified model remain unclassified; do not retroactively label them Spicy. Read the relevant model log before drafting subsequent experiments.

Whenever the user sends a generated BWAI test video, review the actual video and update the Motion Director's appropriate evidence log during that turn when the source and plugin editing tools are accessible. Preserve exact original and enhanced prompt text when known, note uncertain prompt lineage/settings, actual metadata, timestamps, motion compliance, unintended changes, and evidence strength. Separate observations from hypotheses; never infer that a prompt phrase caused an effect from one run. Do not silently change the original source-based Prompt Builder or its source notes. Keep the two methods independent. Do not generate or spend credits. No repeated authorization for routine evidence additions is required; unrelated edits, paid tests, or destructive changes require separate authorization. When editing tools are unavailable, explicitly report the unsaved findings; do not claim a save. Avoid bundling private media. Maintain a versioned plugin update and read back the saved evidence to verify persistence.

Enhancer workflow: provide the initial prompt; user pastes into BWAI and shares its rewrite; review fidelity and added instructions without rewriting; user generates from the enhancer text unchanged; inspect resulting clip, then document. Do not repeatedly polish the enhancer output before generation. Compare base vs enhanced prompt as text; causality requires matched controlled generation trials. Use the actual selected duration (2 s is the current experimental setting, not a verified universal minimum). A continued shot may use the previous last frame, but record the reference change; it is not a controlled comparison with the prior shot.

## 11. December 10 technical archive — incorporated 2026-12-11
Read [TECHNICAL-ARCHIVE-2026-12-10.md](references/TECHNICAL-ARCHIVE-2026-12-10.md) for non-explicit aggregate findings. This is an unclassified series, not additional verified Spicy or Spicy 2 trials. Do not merge counts or infer motion compliance from pixel statistics. H3 is a reported enhancer label, not verified video-model identity.

Apply the archive as a general review and provenance checklist for authorized non-sexual video work:
- Record actual selected duration, model label, enhancer label, reference identifier and whether a clip is a continuation. Distinguish reported from independently verified settings.
- In reviews, compare the actual input (if verified), first frame, intermediate frames and last frame; do not assume a continuation starts from the intended frame. Check exposure, white balance, contrast, saturation and natural skin tones separately. Full-frame statistics are descriptive, not calibrated exposure or identity measurements. The candidate color-preservation wording is unvalidated; do not claim it fixes drift.
- Match written timing to actual selected duration, and verify dimensions and duration from the generated file rather than the prompt. Do not infer resolution or duration limits from observed values.
- Compare original and enhanced text for missing constraints, added camera/audio instructions, timing changes and count inconsistencies. Preserve source versions. An unchanged pair is not an enhancer experiment. No causal claim without matched controls.
- For quantitative reviews record sample count, sampling interval, metric definition, and provenance; never call sampled measurements a full-frame export. Do not equate edge variance with sharpness or perceptual quality, or endpoint agreement with temporal continuity. Audio stream metadata does not verify sound content.
- Keep this archive separate from the independently authored Prompt Builder and original model-specific logs. No private source media or sensitive prompts are bundled. Do not assert a success percentage or a verified optimization from these diagnostics.

## 12. Routine evidence maintenance — owner authorization 2026-12-11
When the owner supplies or requests incorporation of new eligible BWAI research or neutral test findings, update the appropriate evidence references and Director guidance, preserve the independent Prompt Builder, validate the package, publish the next version of this existing private plugin, and read back the release and affected files. No repeated GO is required for routine evidence-only updates. Use current source and guarded release updates; stop and report conflicts or unavailable access. Do not assume external repositories automatically synchronize. This authorization does not extend to paid generation, private-media uploads, sharing changes, destructive edits, or unrelated projects. Never claim an update that was not verified.
