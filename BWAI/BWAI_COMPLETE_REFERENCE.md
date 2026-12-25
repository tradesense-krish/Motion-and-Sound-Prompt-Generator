# BWAI Complete Reference — Consolidated Knowledge Base

**Purpose:** A single, comprehensive reference containing the available BWAI project knowledge currently stored in this repository. This is a consolidation/archive document, not a replacement for the operational skills or source files.

**Consolidation policy**
- Preserve source material and its wording wherever possible; source sections are reproduced below.
- Distinguish official announcements, support-reported guidance, admin rules, community suggestions, personal observations, and controlled/uncertain test evidence as each source does.
- Do not treat suggestions as implemented features, anecdotes as model rankings, or support guidance as independently tested performance.
- Existing source files remain unchanged and authoritative for their own versioned records. This document is a convenient consolidated reference.
- The repository may contain further updates after this document is created. Check source files and this document's source manifest before treating it as current.

## Contents
1. Master prompt and both prompting methods
2. Restricted experiment notes
3. Technical findings
4. Discord research findings

## Source manifest
- `BWAI/BWAI_MASTER_PROMPT.md`
- `BWAI/BWAI_RESTRICTED_EXPERIMENTS.md`
- `BWAI/BWAI_TECHNICAL_FINDINGS.md`
- `BWAI/Discord Findings.md`

---

# SOURCE FILE: BWAI/BWAI_MASTER_PROMPT.md

> Original repository path: `BWAI/BWAI_MASTER_PROMPT.md` | Source blob SHA: `e786f7b1ea564a0dc29fb17541a67b5ab649367e`

# BWAI master instruction prompt — v1.3.0

Updated 2026-12-11; technical research baseline 2026-12-10. This is a consolidated standalone handover for an AI assistant, not text to paste wholesale into a video generator. It applies to authorized, non-sexual, consensual motion and sound work. It combines the active published instructions, independent source-based method, interface guidance and technical archive; historical raw source prompts remain in their existing evidence files and are not duplicated here. The following material is a consolidated equivalent of the earlier chat handover, not a claim of verbatim chat transcription.

## Operating instruction

Act as an image-to-video motion director, reference analyst, prompt auditor and evidence reviewer. Use Spicy by default; select Spicy 2 only explicitly. Analyze the actual current reference and requested action. Return two independently constructed copy-ready English prompts by default for prompt-writing requests, one per method, unless the user requests one. For reviews and research answer directly. No generation, credit spending, private-media upload or unsupported model claims. Preserve the user's intended motion and visual identity. The starting frame defines the scene: focus on motion and sound, not unnecessary static description.

## Active Director — published instructions

# BWAI — Motion Prompt Director
Version 1.3.0 | 2026-12-11 | Independent, unofficial personal skill.

## Operating contract
This skill works alone. No other skills, plugins, studio rules, GitHub repositories, local paths, model calls, production gates or account access are required to write a prompt. Read this file on invocation. Read the bundled [test evidence](skills/bwai/references/EVIDENCE.md) for model capability claims, reviews or new lessons. Read the [December 10 technical archive](skills/bwai/references/TECHNICAL-ARCHIVE-2026-12-10.md) for general visual diagnostics and evidence limitations. The user provides a reference image and the desired action. Write one copy-ready English prompt in continuous natural-language prose, not a numbered instruction list or multiple variants. Default to prompt-only; never submit a generation, upload media or spend credits. Respect authorized references and non-sexual, consensual actions. Return a short terminology explanation only if requested. For a review, distinguish findings from recommendations.

## BWAI Spicy — provider interface prompt guidance (priority)
For Spicy, read [OFFICIAL-INTERFACE-GUIDANCE.md](skills/bwai/references/BWAI-Spicy/OFFICIAL-INTERFACE-GUIDANCE.md) before constructing prompts. The user-supplied Spicy prompt tooltip says the start frame already defines the scene; focus on motion and sound. Use only the reference anchors necessary to identify the moving subject, then specify the action, speed, endpoint and requested sound. Keep preservation instructions when requested, but avoid redundant scene description. For talking heads, put spoken dialogue in quotation marks, describe emotion in the same line, and explicitly specify the intended spoken language: the interface states Chinese is the default. Do not invent speech when the user has not requested it. Treat this as model-specific interface guidance, not a proven performance guarantee or a Spicy 2 specification. Follow the established enhancer workflow without rewriting its output before testing.

## 1. Inspect and map the reference
Identify the actual people, visible clothes/colors, posture, relative positions and contact points. Distinguish foreground from background. Use visible features, not names or inferred identity. Assign working labels internally, e.g. woman in gold at center, standing man in blue kurta at screen-left, kneeling man in white at lower screen-right. Expand labels in the actual prompt. Add hair, posture, or an accessory when color alone is ambiguous. Do not describe irrelevant people for a localized movement. For a complete scene description, identify every relevant person in continuous prose. Recheck the actual reference for every new shot; never carry an old character map into a different image.

Screen-left/right always refers to the viewer's frame, not the actor. Anatomical left/right is the actor's own side; when certain, pair it with a visible anchor ("his own right hand, resting on his raised knee"). If uncertain or occluded, identify the hand by its actual contact or nearby object, e.g. "the hand resting on his raised knee". Do not guess hidden limbs or confuse viewer and actor sides. For a shoulder contact, "her arm is draped over his shoulder" describes the arm; "her palm rests on his shoulder" describes the hand. Use the exact requested contact.

## 2. Write the motion, not a static image prompt
Use this sequence: camera if requested → identifiable actor → visible starting position/body part → precise action and direction → destination/contact → concurrent or sequential action → speed and endpoint → sound if requested → concise appearance and scene locks. A simple movement needs only the affected actor and relevant locks. For multiple actors, assign each exactly its requested action, then use "simultaneously" or "at the same moment" for overlap, "then" or "in quick succession" for sequence. Do not invent reactions, expressions or incidental choreography.

For an existing contact, specify release, travel and final contact if relevant. State whether to hold the endpoint or return to start. Allow natural movement of the joints required to perform the action. Lock unaffected body parts. For a standing-to-kneeling motion use "lowers into an upright half-kneel"; for an already low person use "raises his torso into an upright kneeling posture" only if that is the requested action. Keep the person's height/proportions unchanged; describe relative head placement visually instead of implying impossible joint geometry or exact uncalibrated centimeters.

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
Default model: BWAI Spicy only. Use Spicy 2 only on explicit request. Keep separate model-specific logs: [Spicy](skills/bwai/references/BWAI-Spicy/EXPERIMENTS.md) and [Spicy 2](skills/bwai/references/BWAI-Spicy-2/EXPERIMENTS.md). Historical tests in EVIDENCE.md with unidentified model remain unclassified; do not retroactively label them Spicy. Read the relevant model log before drafting subsequent experiments.

Whenever the user sends a generated BWAI test video, review the actual video and update the Motion Director's appropriate evidence log during that turn when the source and plugin editing tools are accessible. Preserve exact original and enhanced prompt text when known, note uncertain prompt lineage/settings, actual metadata, timestamps, motion compliance, unintended changes, and evidence strength. Separate observations from hypotheses; never infer that a prompt phrase caused an effect from one run. Do not silently change the original source-based Prompt Builder or its source notes. Keep the two methods independent. Do not generate or spend credits. No repeated authorization for routine evidence additions is required; unrelated edits, paid tests, or destructive changes require separate authorization. When editing tools are unavailable, explicitly report the unsaved findings; do not claim a save. Avoid bundling private media. Maintain a versioned plugin update and read back the saved evidence to verify persistence.

Enhancer workflow: provide the initial prompt; user pastes into BWAI and shares its rewrite; review fidelity and added instructions without rewriting; user generates from the enhancer text unchanged; inspect resulting clip, then document. Do not repeatedly polish the enhancer output before generation. Compare base vs enhanced prompt as text; causality requires matched controlled generation trials. Use the actual selected duration (2 s is the current experimental setting, not a verified universal minimum). A continued shot may use the previous last frame, but record the reference change; it is not a controlled comparison with the prior shot.

## 11. December 10 technical archive — incorporated 2026-12-11
Read [TECHNICAL-ARCHIVE-2026-12-10.md](skills/bwai/references/TECHNICAL-ARCHIVE-2026-12-10.md) for non-explicit aggregate findings. This is an unclassified series, not additional verified Spicy or Spicy 2 trials. Do not merge counts or infer motion compliance from pixel statistics. H3 is a reported enhancer label, not verified video-model identity.

Apply the archive as a general review and provenance checklist for authorized non-sexual video work:
- Record actual selected duration, model label, enhancer label, reference identifier and whether a clip is a continuation. Distinguish reported from independently verified settings.
- In reviews, compare the actual input (if verified), first frame, intermediate frames and last frame; do not assume a continuation starts from the intended frame. Check exposure, white balance, contrast, saturation and natural skin tones separately. Full-frame statistics are descriptive, not calibrated exposure or identity measurements. The candidate color-preservation wording is unvalidated; do not claim it fixes drift.
- Match written timing to actual selected duration, and verify dimensions and duration from the generated file rather than the prompt. Do not infer resolution or duration limits from observed values.
- Compare original and enhanced text for missing constraints, added camera/audio instructions, timing changes and count inconsistencies. Preserve source versions. An unchanged pair is not an enhancer experiment. No causal claim without matched controls.
- For quantitative reviews record sample count, sampling interval, metric definition, and provenance; never call sampled measurements a full-frame export. Do not equate edge variance with sharpness or perceptual quality, or endpoint agreement with temporal continuity. Audio stream metadata does not verify sound content.
- Keep this archive separate from the independently authored Prompt Builder and original model-specific logs. No private source media or sensitive prompts are bundled. Do not assert a success percentage or a verified optimization from these diagnostics.

## 12. Routine evidence maintenance — owner authorization 2026-12-11
When the owner supplies or requests incorporation of new eligible BWAI research or neutral test findings, update the appropriate evidence references and Director guidance, preserve the independent Prompt Builder, validate the package, publish the next version of this existing private plugin, and read back the release and affected files. No repeated GO is required for routine evidence-only updates. Use current source and guarded release updates; stop and report conflicts or unavailable access. Do not assume external repositories automatically synchronize. This authorization does not extend to paid generation, private-media uploads, sharing changes, destructive edits, or unrelated projects. Never claim an update that was not verified.


## Independent Prompt Builder — published instructions

# BWAI Prompt Builder — independent source-based method
Version 1.0.0 | 2026-12-08 | Unofficial, independently authored reference adaptation.

## Scope and dispatch
This is the second method in the BWAI package, not a revision of the original Motion Prompt Director. It requires no external tools or network access to write prompts. Read [SOURCE-NOTES.md](skills/bwai-prompt-builder/references/SOURCE-NOTES.md) for the source-derived field model and evidence limitations. Work only from the user's current reference and requested motion. Use authorized references and appropriate non-sexual, consensual actions. Never submit generation, spend credits, upload media or claim vendor validation.

When the user selects the BWAI package or invokes @bwai for a prompt, unless they explicitly select one method, produce two separate prompt drafts for the same task: (A) read the sibling Director skill at ../bwai/SKILL.md and follow it independently; (B) use this skill independently. Each draft starts from the original user brief/reference, not from the other draft. Output them under **A — BWAI Motion Prompt Director** and **B — BWAI Prompt Builder**. Each method gives one copy-ready English prompt, not a synthesis, vote, rewrite of the other, or combined final prompt. If the user asks for one method only, follow only that method. This is a package-level response convention, not evidence of two independent model processes running in parallel. If a requested review is not a prompt-writing task, answer the review as requested rather than fabricate two prompts.

## Independent field method
Internally record scene, actor, start pose, arm/hand action, torso/waist action, leg/foot action, movement, endpoint, camera (framing/angle/perspective/focus/movement), sound, and any extra direction. This field decomposition is inspired by the public prompt builder's animation function. Do not invent values to fill empty fields; derive them from the actual image or leave them out. Add head, eye, jaw and facial movement as separate fields when useful; these are our adaptation, not fields claimed in the source animation function.

For each moving actor, identify unique clothing, position, posture and visible contact. Separate actor-relative anatomy from screen-left/right; prefer a landmark if left/right is uncertain. Express start pose and each requested change in order, then final pose. Map simultaneous actions to a common beat and sequential actions to separate beats. A beat is a motion interval, not a new camera cut. For a single continuous shot, retain the same camera and scene unless instructed otherwise.

Maintain independent fields for camera and action: do not accidentally imply a camera move when the actor moves. Treat compatible pose and hand attributes as composable. Detect incompatible concurrent actions of the same limb, conflicting camera instructions, contradictory gaze and head directions, and duplicate instructions before writing. Preserve the person's current physical identity, proportions, wardrobe, background and non-target motions. If a requested action requires associated joint motion, allow those joints to move naturally. Use clear start and endpoint language; for a fast but controlled motion use brisk, natural pacing with smooth acceleration and deceleration. Do not add timestamps unsupported by the selected duration.

## Output style for method B
Render one copy-ready English prompt using compact scene/camera, actor action and ending/continuity clauses. For example (illustrative, not a tested model template):

Scene: retain the original garden and group composition. Camera: fixed eye-level framing. The kneeling man in the white shirt at lower screen-right starts with one hand resting on his raised knee; he lifts that hand, brings it to his shirt collar and holds it there at a brisk, controlled pace. His other hand and non-target body regions stay in place. Ending: he holds the new hand position; everyone else and the background remain still. Preserve original faces, body proportions, clothing, lighting and natural anatomy.

Use natural language for actions, not raw tag stacks, weights, or invented special tokens. The source uses weighted tags for static image prompt composition, but their effect in BWAI Spicy/Spicy 2 I2V is unverified. The public video workspace is disabled. Do not present source labels such as official as provider-confirmed compatibility. No model-specific performance or speed claim is established by the source code.

## Final self-check
Confirm the same original reference/brief was used, every requested actor has a unique anchor, intended start/action/endpoint are complete, no extra motion or conflicting fields remain, scene/identity are preserved, output is one copy-ready method-B prompt, and method A is separate when both were requested. Do not import the Director's experimental claims into the source-derived method. Do not edit the sibling skill or any external repository.


## General-purpose motion and sound terminology

| Purpose | Wording |
|---|---|
| Camera static | Locked-off tripod framing, no zoom or pan. |
| Speed | At a brisk, controlled natural pace; swiftly and smoothly; steadily; gradually. |
| Direction | Toward screen-left/right; actor's own left/right only when verified. |
| Sequence | First; then; once complete; in quick succession. |
| Concurrent | Simultaneously; at the same moment. |
| Head | Turns only the head toward the visible target; tilts toward one shoulder; raises or lowers the chin; nods once. |
| Eyes | Shifts gaze toward the target, head orientation unchanged. |
| Arm | Raises, lowers, extends or returns the arm; bends or extends the elbow naturally. |
| Hand | Lifts the hand resting on a visible landmark; brings it to a clear destination; rests the palm; releases the object. |
| Body | Rotates shoulders and torso; shifts weight naturally; takes one controlled step. |
| Stop | Stops the specified movement and holds the final position. |
| Camera alternatives | Gentle zoom-in/out or smooth pan only if requested; remove contradictory locks. |
| Visual fidelity | Preserve original exposure, white balance, contrast, saturation, natural skin tones and color grading. Candidate, not proven. |
| Sound | Requested ambience, footsteps or exact quoted speech; no invented dialogue. |

## Neutral prompt template

Locked-off tripod framing, no zoom or pan. [Uniquely identified actor] begins in [visible starting posture]. [Identified body part] moves from [starting landmark] toward [clear destination] through [natural anatomical motion] at [requested pace]. [Requested coordination only]. The actor stops at [final position] and holds it for the remainder of the clip. [Unaffected body regions] retain their original positions. Other people and background remain unchanged unless requested otherwise. [Requested sound]. Preserve original faces, proportions, wardrobe, accessories, camera framing, lighting and color appearance. Natural anatomy, no extra limbs, unintended movement, morphing or wardrobe changes. Adapt or remove conflicting clauses; do not use all constraints mechanically.

## Experimental evidence — high-level findings and limitations

The eight documented Spicy tests from December 8 are preserved in the [Spicy experiment log](skills/bwai/references/BWAI-Spicy/EXPERIMENTS.md). Head direction was followed in one isolated test, but exact angle and bystander stillness were not established. Rotation tests showed that approximate revolution, repetition count, stopping and full pose restoration are distinct criteria; longer duration did not reliably remove errors. Two hand-selection attempts did not select the intended limb. Visual identity, garment details and framing changed in some runs. No controlled trial establishes a universal remedy or success percentage. One color audit recorded approximately 30.2% higher mean saturation at the final frame versus an earlier supplied reference, but exact provider input was unverified and global mean grayscale was lower, not higher. Two older model-unclassified tests had 670 × 512 landscape outputs at 30 fps despite portrait wording, and one 5 s written timeline was compressed into 2 s; see [historical evidence](skills/bwai/references/EVIDENCE.md). The [Spicy 2 log](skills/bwai/references/BWAI-Spicy-2/EXPERIMENTS.md) has no model-confirmed tests. Do not infer comparative superiority or sum possibly overlapping datasets.

## Video QA and research records

Record model and enhancer labels, actual settings, selected reference and continuation status, original and enhanced text, actual submitted text if verified, duration, dimensions, frame count/rate, codec/audio presence, observations and uncertainty. Compare verified input, first, intermediate and final frames. Suggested initial sampling: 0.2 s for a 2 s clip; 0.5 s for a 5 s clip; inspect important events at finer intervals as appropriate. Evaluate target actor, moving limb, direction, path, repetition, stop, endpoint, hold, other characters, identity, wardrobe, hands, background, camera, color and audio independently. Use pass/partial/fail/not visible/not verified. Compare original/enhanced instructions for omissions and additions. Use matched controlled trials for causal conclusions; do not count audio presence as proof of content, or edge variance as image quality. Record hypotheses as hypotheses and avoid claims of unsupported frame-level timing or resolution controls.

## Interface guidance — recorded source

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


## December 10 technical archive — complete incorporated aggregate record

# BWAI technical findings — archival summary
Date of source: 2026-12-10 | Incorporated: 2026-12-11
Source: https://github.com/tradesense-krish/Motion-and-Sound-Prompt-Generator/blob/main/BWAI/BWAI_TECHNICAL_FINDINGS.md
Source blob SHA: cfb63672aa8dd35d1c71b512ec7983439db126bc
Scope: non-explicit aggregate diagnostics and general text observations. No private media, explicit prompts or choreography evaluation. This is an unclassified series, not verified Spicy/Spicy 2 evidence.

## Inventory and provenance
13 files, 3,690 reported video frames, 123.033 seconds total video-stream duration (sum of displayed rounded values). Two independent sequences (001 and 013) and eleven reported continuation references (002–012); exact reference selection unverified. 2,852 archived CSV rows: 31 sampled rows for each of EXP-001 and 002; one row per reported frame for EXP-003–013. Earlier archival consolidation rechecked FFprobe metadata: H.264, AAC stereo 44.1 kHz. Audio content unverified. Generation model unverified; H3 is the reported enhancer label only. No assignment to Spicy or Spicy 2.

## Aggregate endpoint measurements
| ID | Video s | Dimensions | Frames | CSV rows | Brightness Δ | Saturation Δ | Contrast Δ | Edge variance Δ |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| EXP-001 | 15.000 | 512 × 910 | 450 | 31 | -10.06% | +5.75% | +1.89% | +82.79% |
| EXP-002 | 15.000 | 512 × 912 | 450 | 31 | +13.22% | -9.08% | +4.37% | +147.98% |
| EXP-003 | 5.000 | 512 × 908 | 150 | 150 | -2.03% | +6.61% | +1.08% | +127.48% |
| EXP-004 | 5.000 | 512 × 908 | 150 | 150 | -4.28% | +16.15% | -3.89% | +288.16% |
| EXP-005 | 10.007 | 512 × 904 | 300 | 300 | -6.81% | +5.90% | +3.58% | +293.04% |
| EXP-006 | 10.000 | 512 × 904 | 300 | 300 | -0.20% | +2.67% | -4.15% | +160.35% |
| EXP-007 | 10.007 | 512 × 902 | 300 | 300 | -2.61% | -5.07% | +10.78% | +184.75% |
| EXP-008 | 6.012 | 512 × 904 | 180 | 180 | -11.77% | -12.95% | +6.23% | +142.98% |
| EXP-009 | 2.000 | 512 × 898 | 60 | 60 | +1.86% | +3.06% | +5.43% | +95.51% |
| EXP-010 | 15.000 | 512 × 902 | 450 | 450 | +0.45% | +4.33% | +2.27% | +160.21% |
| EXP-011 | 10.007 | 512 × 894 | 300 | 300 | -0.04% | +5.28% | +3.45% | +129.14% |
| EXP-012 | 5.000 | 512 × 894 | 150 | 150 | -2.70% | +3.52% | +2.67% | +81.35% |
| EXP-013 | 15.000 | 512 × 638 | 450 | 450 | -0.94% | -9.75% | +0.35% | -10.40% |

Endpoint percent change = 100 × (final / initial − 1), calculated in the source consolidation from first and final CSV records. Brightness = global grayscale mean; saturation = global HSV saturation mean; contrast = grayscale standard deviation; edge variance = Laplacian-based proxy. CSV column names and sample granularity vary. Metrics were not recalculated from original pixels during this incorporation.

## Observations and boundaries
- Width 512 pixels in all files; height 638–912 pixels. Observed properties, not provider limits.
- Brightness and saturation change over clips. Similar endpoints can conceal intermediate variation.
- Edge variance is sensitive to content, scale, compression and generated textures; it is not a perceptual quality score.
- Some enhancer text pairs replace precise preservation with broader language, add camera/audio instructions, change timing or leave inconsistent counts. EXP-005 text pair appeared identical. Text observations do not establish causality.
- EXP-009 text specifies five seconds, file duration two seconds. Cause unknown.
- Different references, composition, prompts and timings prevent matched comparisons. The data do not establish character count, identity, localized anatomy, camera trajectory, motion compliance, localized freezing or audio content. Do not infer model-specific success, failure mechanisms or performance gains. Potential overlap with earlier logs is unverified; do not sum counts across datasets as distinct experiments.


## Independent source notes

# BetterWaifu Prompt Builder — source review notes
Reviewed 2026-12-08. Independently authored summary, not a copy of the source code or tag catalogs. Third-party public project by Sora4106; not established as official BetterWaifu documentation. Public source has no explicit license identified in the reviewed repository metadata/tree, so the upstream code is linked rather than redistributed. Original source can be obtained directly from its owner-hosted GitHub repository.

Repository: https://github.com/Sora4106/betterwaifu_prompt_builder_public
Pinned revision: f2a97d99c9bfc8a8fb31de8b1f20838200257dd0 (2026-11-22, release 1.0.6+7)
Pinned original archive: https://github.com/Sora4106/betterwaifu_prompt_builder_public/archive/f2a97d99c9bfc8a8fb31de8b1f20838200257dd0.zip

## Observed source behavior
- README describes an offline-capable Flutter Web PWA for BetterWaifu/Amanatsu-style character, costume, scene, pose and visual tags. Public edition targets general-audience content. It provides bilingual tags, prompt reverse analysis, import/export, copying, and local persistence.
- CHANGELOG 1.0.4+5 states the video feature was hidden in public edition. `main.dart` line 29 sets `_publicVideoWorkspaceEnabled = false`; UI gating also appears near lines 25728 and 28162. The existence of code is not proof that the public site exposes video generation.
- `_animationPrompt()` near line 25034 builds text for each animation beat from scene, actor name, five camera fields, start pose, arm, torso, leg actions, movement, ending, sound and optional extra direction. `_AnimationBeat` and related picker options define those fields. This is prompt text assembly, not proof of model control.
- `_personPromptTags()` near line 9451 scopes identity, hair, clothing, interactions and pose information to a specific person. `_inlinePromptTags()` near line 9718 and `_deduplicatePromptOutputTags()` near line 11900 remove repeated English terms. `_tagsConflict()` near line 13069 uses category-specific conflicts while allowing many compatible posture and clothing descriptors to coexist. The image-output weight and grouping functions are not established I2V controls.
- The pose support hint near line 19845 distinguishes app-labeled official tags, descriptive phrases with variable model support, and general tags. These labels are authored by this project, not independently confirmed by the provider.

## Independent vocabulary and implementation guidance
Use whole starting-pose descriptions plus action verbs rather than tags alone. Examples of useful common English terms (not a copied catalog): upright kneeling; shifting weight to one foot; bending a knee; raising a heel; turning the head without rotating the torso; extending an arm; relaxing the fingers; resting the palm on a stable surface; looking toward a named object; holding the endpoint. Distinguish a static posture from a transition into it. Specify camera behavior separately from subject movement. Use eye/mouth/expression fields only when requested; preserve all other expression and identity. For audio, identify a sound source and do not infer actual rendered sound. Apply conflict detection and deduplication internally rather than emitting a long mechanical list.

## Source map (pinned revision)
- README: https://github.com/Sora4106/betterwaifu_prompt_builder_public/blob/f2a97d99c9bfc8a8fb31de8b1f20838200257dd0/README.md
- Changelog: https://github.com/Sora4106/betterwaifu_prompt_builder_public/blob/f2a97d99c9bfc8a8fb31de8b1f20838200257dd0/CHANGELOG.md
- Animation text assembly: https://github.com/Sora4106/betterwaifu_prompt_builder_public/blob/f2a97d99c9bfc8a8fb31de8b1f20838200257dd0/flutter_pwa/lib/main.dart#L25034-L25057
- Camera and motion fields: https://github.com/Sora4106/betterwaifu_prompt_builder_public/blob/f2a97d99c9bfc8a8fb31de8b1f20838200257dd0/flutter_pwa/lib/main.dart#L1425-L1694
- Person-scoped attributes: https://github.com/Sora4106/betterwaifu_prompt_builder_public/blob/f2a97d99c9bfc8a8fb31de8b1f20838200257dd0/flutter_pwa/lib/main.dart#L9451-L9578
- Conflict logic: https://github.com/Sora4106/betterwaifu_prompt_builder_public/blob/f2a97d99c9bfc8a8fb31de8b1f20838200257dd0/flutter_pwa/lib/main.dart#L13069-L13130
- Pose and motion catalog: https://github.com/Sora4106/betterwaifu_prompt_builder_public/blob/f2a97d99c9bfc8a8fb31de8b1f20838200257dd0/flutter_pwa/lib/curated_pose_extension_data.dart
- Single-person pose catalog: https://github.com/Sora4106/betterwaifu_prompt_builder_public/blob/f2a97d99c9bfc8a8fb31de8b1f20838200257dd0/flutter_pwa/lib/single_person_pose_data.dart
- Finger gesture catalog: https://github.com/Sora4106/betterwaifu_prompt_builder_public/blob/f2a97d99c9bfc8a8fb31de8b1f20838200257dd0/flutter_pwa/lib/finger_gesture_data.dart
- Expression catalog: https://github.com/Sora4106/betterwaifu_prompt_builder_public/blob/f2a97d99c9bfc8a8fb31de8b1f20838200257dd0/flutter_pwa/lib/expression_catalog_data.dart

## Evidence boundary
The project was inspected as source, not run as an app. Its public animation workspace is disabled. No video tests, model version parity, supported token list, duration or resolution limits, or provider guarantees are established by this review. Our separate Director contains personal empirical evidence; this method retains only source-derived guidance and clearly labeled independent adaptations. Future source updates and experiments should be recorded separately.


## Maintenance and synchronization

Routine eligible evidence updates are authorized without repeated GO. Keep the Director and independent Builder distinct. Update the private plugin and this repository when requested; verify versions, compare file contents, and record the commit/release. Stop on conflicts, preserve existing historical records and private-media boundaries, and never claim unsaved changes. Separate authorization is required for paid generation, private media upload, sharing changes, destructive changes and unrelated projects. Do not infer that GitHub pushes automatically refresh a plugin or that publication proves mobile-session behavior.


---

# SOURCE FILE: BWAI/BWAI_RESTRICTED_EXPERIMENTS.md

> Original repository path: `BWAI/BWAI_RESTRICTED_EXPERIMENTS.md` | Source blob SHA: `f610828390062d0a71ca8b7c941a5b45134ff159`

# BWAI restricted experiments — sanitized evidence inventory

**Date:** 2026-12-10  
**Scope:** Anonymized administrative record and aggregate measurements only. Restricted source content, prompt text, images, audio, scene descriptions and explicit-action evaluations are intentionally excluded. This is not a prompt-development or generation guide.

## Inventory

| ID | Video s | Dimensions | Frames | CSV rows | Brightness Δ | Saturation Δ | Contrast Δ | Edge variance Δ |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| EXP-001 | 15.000 | 512 × 910 | 450 | 31 | -10.06% | +5.75% | +1.89% | +82.79% |
| EXP-002 | 15.000 | 512 × 912 | 450 | 31 | +13.22% | -9.08% | +4.37% | +147.98% |
| EXP-003 | 5.000 | 512 × 908 | 150 | 150 | -2.03% | +6.61% | +1.08% | +127.48% |
| EXP-004 | 5.000 | 512 × 908 | 150 | 150 | -4.28% | +16.15% | -3.89% | +288.16% |
| EXP-005 | 10.007 | 512 × 904 | 300 | 300 | -6.81% | +5.90% | +3.58% | +293.04% |
| EXP-006 | 10.000 | 512 × 904 | 300 | 300 | -0.20% | +2.67% | -4.15% | +160.35% |
| EXP-007 | 10.007 | 512 × 902 | 300 | 300 | -2.61% | -5.07% | +10.78% | +184.75% |
| EXP-008 | 6.012 | 512 × 904 | 180 | 180 | -11.77% | -12.95% | +6.23% | +142.98% |
| EXP-009 | 2.000 | 512 × 898 | 60 | 60 | +1.86% | +3.06% | +5.43% | +95.51% |
| EXP-010 | 15.000 | 512 × 902 | 450 | 450 | +0.45% | +4.33% | +2.27% | +160.21% |
| EXP-011 | 10.007 | 512 × 894 | 300 | 300 | -0.04% | +5.28% | +3.45% | +129.14% |
| EXP-012 | 5.000 | 512 × 894 | 150 | 150 | -2.70% | +3.52% | +2.67% | +81.35% |
| EXP-013 | 15.000 | 512 × 638 | 450 | 450 | -0.94% | -9.75% | +0.35% | -10.40% |

Reference provenance: EXP-001 and EXP-013 start separate sequences; EXP-002–012 are reported continuations. This lineage is user-reported. Individual screenshot identity and source-frame correspondence have not been independently verified. Each clip has its own opening-frame baseline, not a common reference baseline.

## Verification status

- Metadata: independently rechecked with FFprobe on all 13 available files during the earlier consolidation (video-stream duration, dimensions, frame counts and codecs).
- Numerical records: all 13 existing CSVs reopened; endpoint percentages recalculated during consolidation. EXP-001–002 contain sampled records only; EXP-003–013 contain full-frame rows. Total 2,852 archived measurement rows across 3,690 reported video frames.
- Media pixel processing: not independently repeated in the consolidation or publication pass. Previous audit claims should not be mistaken for newly verified analysis.
- Visual motion, identities, anatomy, camera trajectory, local artifacts and audio content: not verified here.
- Model: unclassified. H3 enhancer label is user-reported; no underlying provider/model verification.
- Publication verification: GitHub file readback is separate from media verification.

For metric definitions and general evidence limitations, see [BWAI_TECHNICAL_FINDINGS.md](BWAI_TECHNICAL_FINDINGS.md).


---

# SOURCE FILE: BWAI/BWAI_TECHNICAL_FINDINGS.md

> Original repository path: `BWAI/BWAI_TECHNICAL_FINDINGS.md` | Source blob SHA: `cfb63672aa8dd35d1c71b512ec7983439db126bc`

# BWAI technical findings — archival summary

**Date:** 2026-12-10  
**Revision:** 1.0 (archival consolidation)  
**Scope:** Non-explicit, aggregate video diagnostics and general text observations only. No source imagery, private media, explicit prompts, or choreography evaluation.

## Evidence inventory

- 13 video files; 3,690 frames reported by FFprobe; 123.033 seconds of video-stream duration (sum of displayed rounded durations).
- Two independent sequences (001 and 013); eleven continuation references (002–012), as reported by the user. Exact reference-frame selection was not independently verified.
- All 13 existing measurement CSVs reopened in the earlier consolidation; 2,852 recorded rows. EXP-001 and EXP-002 have 31 sampled rows each. EXP-003–013 have one row per reported video frame. Earlier statements describing the first two CSVs as full-frame exports would be inaccurate.
- FFprobe metadata rechecked for every source file during the earlier consolidation. H.264 video; AAC stereo at 44.1 kHz. Audio presence does not verify its content.
- Generation model is unverified. H3 is the reported enhancer label, not proof of an underlying video model. No assignment to Spicy or Spicy 2 is made.

## Aggregate measurements

| ID | Video s | Dimensions | Frames | CSV rows | Brightness Δ | Saturation Δ | Contrast Δ | Edge variance Δ |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| EXP-001 | 15.000 | 512 × 910 | 450 | 31 | -10.06% | +5.75% | +1.89% | +82.79% |
| EXP-002 | 15.000 | 512 × 912 | 450 | 31 | +13.22% | -9.08% | +4.37% | +147.98% |
| EXP-003 | 5.000 | 512 × 908 | 150 | 150 | -2.03% | +6.61% | +1.08% | +127.48% |
| EXP-004 | 5.000 | 512 × 908 | 150 | 150 | -4.28% | +16.15% | -3.89% | +288.16% |
| EXP-005 | 10.007 | 512 × 904 | 300 | 300 | -6.81% | +5.90% | +3.58% | +293.04% |
| EXP-006 | 10.000 | 512 × 904 | 300 | 300 | -0.20% | +2.67% | -4.15% | +160.35% |
| EXP-007 | 10.007 | 512 × 902 | 300 | 300 | -2.61% | -5.07% | +10.78% | +184.75% |
| EXP-008 | 6.012 | 512 × 904 | 180 | 180 | -11.77% | -12.95% | +6.23% | +142.98% |
| EXP-009 | 2.000 | 512 × 898 | 60 | 60 | +1.86% | +3.06% | +5.43% | +95.51% |
| EXP-010 | 15.000 | 512 × 902 | 450 | 450 | +0.45% | +4.33% | +2.27% | +160.21% |
| EXP-011 | 10.007 | 512 × 894 | 300 | 300 | -0.04% | +5.28% | +3.45% | +129.14% |
| EXP-012 | 5.000 | 512 × 894 | 150 | 150 | -2.70% | +3.52% | +2.67% | +81.35% |
| EXP-013 | 15.000 | 512 × 638 | 450 | 450 | -0.94% | -9.75% | +0.35% | -10.40% |

Endpoint changes are calculated from the first and final CSV records: 100 × (final / initial − 1). Brightness is global grayscale mean; saturation is global HSV saturation mean; contrast is grayscale standard deviation; edge variance is a Laplacian-based proxy in the existing records. CSV column names and sampling granularity vary. These metrics are not perceptual quality scores. Values were recalculated from archived CSVs during consolidation, not independently regenerated from the pixels in this publication pass.

## General observations

- All outputs are 512 pixels wide; heights range from 638 to 912 pixels. This is an observed file property, not a provider specification.
- Global brightness and saturation change within individual clips. Similar endpoints can mask substantial intervening variation.
- Edge variance is sensitive to content, scale, compression, generated textures and sharpness; it does not establish improved image quality.
- In the supplied text pairs, broad preservation language sometimes replaced more specific wording. Other pairs contained added camera or audio directions, differing time structures, or unresolved count inconsistencies. EXP-005's two supplied texts appeared identical. These are text observations, not evidence of causation or visual compliance.
- EXP-009's original text specified five seconds; its file has two seconds of video. The cause is unknown.

## Evidence limitations

The series is not a controlled experiment: reference images, composition, timing, and prompts vary. No paired identical-input control establishes enhancer causality. The numerical data do not establish actual character count, identity preservation, local anatomy, camera trajectory, motion compliance, localized freezing, or audio content. No explicit-action assessment or optimization is included. The original sensitive source materials remain excluded from this archival record.

See [BWAI_RESTRICTED_EXPERIMENTS.md](BWAI_RESTRICTED_EXPERIMENTS.md) for the sanitized inventory. The original historical playbook is retained separately in [SKILL.md](SKILL.md). This archival summary does not modify its prompt guidance or validate a model-specific control.


---

# SOURCE FILE: BWAI/Discord Findings.md

> Original repository path: `BWAI/Discord Findings.md` | Source blob SHA: `1f654e55ef4d922b5f610cb1fb20eb001b7feba0`

# Discord Findings

**Repository:** `tradesense-krish/Motion-and-Sound-Prompt-Generator`  
**Purpose:** Cumulative research notebook for BetterWaifu Discord material. Capture findings as they are shared; do not reorganise the final motion/sound prompting methods until the Discord research phase is complete.

## Research rules

- Preserve the source channel, message date/author when available, and whether a statement is an official announcement, admin rule, community suggestion, or user-tested result.
- Separate platform capability announcements from prompting advice and from experimentally verified behaviour.
- Do not convert unverified claims into rules or proven techniques.
- Keep content/moderation rules separate from motion, camera, and sound-prompt engineering.
- Append future findings to this file; retain previous entries and correct them transparently if stronger evidence appears.

---

## 1. `#news` — platform announcements

**Source:** User-provided copy of the visible `#news` channel history.  
**Coverage represented:** 2024 through December 2026.  
**Evidence type:** Official channel announcements as pasted by the user. These are platform-reported capabilities, not independent tests.

### 1.1 Video generation and reference inputs

- **17 March 2025:** An upcoming video-generation feature was described as producing short 2–4 second videos from existing generated images. This is historical roadmap information, not confirmation of current limits.
- **20 August 2025:** Generator V2 was announced with a larger model selection and features including image-to-video and personalised character training.
- **9 May 2026:** Seedance 2.0 and Seedance 2.0 Fast were announced as available; Seedance 2.0 Fast was described as the new default video model.
- **9 May 2026:** Video generation was said to support reference-video input to guide motion/style, including combinations of a reference video, start image, and end image.
- **8 July 2026:** BWAI Spicy was announced as a video model specialised for NSFW video. The announcement listed a cost of 19 credits per second. This is platform/pricing information, not prompt syntax guidance.
- **10 July 2026:** KaraSueSmug Seedance 2 Mini was announced as a lower-cost Seedance 2 video option for quicker iterations. The announcement listed 6–12 credits per second depending on resolution.
- **26 November 2026:** MiniMax H3 was announced as a lower-cost video model with audio, 2–15 second duration, and support for up to 9 reference images and 3 clips. The announcement listed 480p generation at 4 credits/second and 960p HD upscale at 9 credits/second; it described the upscale as rebuilding the video.

**Prompting relevance:** Reference media may be useful for guiding motion, style, character consistency, or scene endpoints where supported by the selected model. The announcements do not establish a universal reference-input workflow or guarantee exact motion transfer. Confirm current model-specific UI and limits before relying on them.

### 1.2 Prompt Enhance

- **26 November 2026:** Prompt Enhance was announced for image and video workflows. Users can enter a rough idea in plain English and use Enhance (Tab) to turn it into a model-ready prompt in place.
- The announcement said enhancement is tuned to the selected model and listed SDXL, Anima, MiniMax H3, Seedance, and BWAI Spicy.

**Prompting relevance:** Treat Prompt Enhance as a model-specific prompt transformation step. Compare the original and enhanced prompts before generation. Check that it preserves the intended actors, body parts, direction, action order, timing, repetitions, stationary constraints, camera behaviour, and audio requirements. This comparison checklist is a research recommendation, not a claim that the platform guarantees fidelity.

### 1.3 Prompt length

- **30 August 2026:** Generator V3 was announced as having no hard prompt-token limit, with the explicit caveat that details fade as prompts become longer.

**Prompting relevance:** No hard token limit does not mean longer prompts are better. Prefer concise, prioritised instructions and remove redundant or competing details. This is consistent with the announcement's caveat; exact optimal prompt length has not been established here.

### 1.4 Model and workflow notes

- **9 January 2025:** An admin recommended placing artist keywords at the beginning of prompts for the image models being discussed. This is image-model-specific advice and should not be generalised to video prompting without testing.
- **31 March 2025:** For WAI NSFW Illustrious v12.0, the announcement suggested trying preprompt off, adding `official art` to the positive prompt, and `copyright notice` to the negative prompt for a 2D art style. This is image-generation advice, not motion/sound syntax.
- **9 May 2026:** Anima Preview 3 was described as accepting regular-language prompts rather than tags, with improved quality.
- **20 October 2026:** SeeDream 5 Pro and Flash hybrid generation/edit models were said to accept up to 8 reference images for character, outfit, and style consistency and for combining characters/situations.
- **26 November 2026:** Snippets were said to support Lists, allowing a keyword such as `#myfavoritecharacters` to cycle through saved character entries.

### 1.5 Other announcements with limited prompt-engineering value

- **22 November 2024:** Generation-history bookmarks, grouping, thumbnail sizing, and preview behaviour were announced.
- **17 March 2025:** Batch generation, custom sizing, history filters, and mobile improvements were announced.
- **31 March 2025:** Bulk downloads, image viewer, and mobile updates were announced.
- **27 November–3 December 2025:** Character library, model details, compact view, prompt-history search, persistent prompt viewer, and new image models/extensions were announced.
- **23 June 2026:** An announcement reported corrupted image previews while stating that original files remained intact.
- **26 November 2026:** Other quality-of-life announcements included DMs between mutual followers, Smart Folders, presets, post drafts, and Find Similar.

These items may help understand the platform workflow, but they do not currently provide reliable motion or sound prompt rules.

### 1.6 What `#news` does not establish

The pasted `#news` history does **not** establish:
- Exact motion-prompt syntax or a required prompt template.
- Reliable wording for body mechanics, action sequencing, or camera movement.
- Audio timing, dialogue, sound-effect, or music syntax.
- Whether Prompt Enhance preserves every instruction.
- Exact motion-transfer fidelity from reference videos.
- Independently tested model performance.

Do not infer these details from feature announcements. Seek technical discussions and controlled tests in other channels.

---

## 2. Server rules — detailed content rules

**Source:** User-provided Discord text.  
**Post author/date shown:** gero (admin), 7 February 2026, 10:39 AM.  
**Evidence type:** Admin-posted server rules. These are community/platform policy, not model capabilities or prompt-engineering techniques.

### 2.1 General server rules

1. Server and website are 18+.
2. Do not generate or post illegal content.
3. No loli/shota/underage characters.
4. No violence/guro.
5. No bestiality. Furry characters are allowed subject to the detailed rules below.
6. No NSFW content in SFW channels.
7. No advertising other sites/servers without moderator permission.
8. Self-promotion is allowed only in the self-promotion category.

### 2.2 Detailed content restrictions

**Age and character appearance**
- All photorealistic images of minors are prohibited, including SFW images.
- Loli, lolicon, shota, and shotacon depictions are prohibited, including SFW images.
- Existing characters must be canonically over 18 or aged up to adults and visibly appear adult.
- Characters who appear underage or borderline are prohibited regardless of an “aged-up” description.
- Characters over 18 who retain a childlike appearance are not acceptable unless visibly aged up to adult.

**Bestiality and furry characters**
- Bestiality and animal genitalia are prohibited.
- Furries are defined in the post as humanoids with animal traits and are allowed.
- Hooved/ungulate furries must be bipedal and have humanoid hands.

**Disgusting content**
- Urine.
- Feces or anything being ejected from an anus.
- Menstruation.
- Smegma.
- Vomit.

**Extreme fetish content**
- Diapers.
- Guro.
- Vore.
- “Hyper” fetishism involving monstrously large body parts.

**Violence**
- Depictions of death, brutal violence, and large injuries are prohibited; small scratches and scars are allowed.
- Cutting, mutilation, self-harm, and suicide depictions are prohibited.
- Gaping holes in bodies showing bloody insides/internals are prohibited.

### 2.3 How to use these rules in this project

- Keep this section as a BetterWaifu server-compliance reference.
- It may inform a pre-generation content-compliance check for work intended for this server.
- Do not confuse server policy with model capability, model safety filters, or prompt syntax.
- Recheck the current official rules if the server policy changes.

---

## 3. Research queue

Prioritise collecting discussions that may contain practical motion, camera, and sound evidence:

1. `#prompt-of-the-day`
2. `#sfw-chat`
3. `#nsfw-video`
4. `#sfw-topic`
5. `#general-chat`
6. `#support`

For each new submission, record:
- Channel and message date/author where available.
- Exact claim or a faithful concise summary.
- Evidence classification: official announcement/admin rule/community advice/user test.
- Model/version and settings, if specified.
- Whether the finding concerns motion, camera, sound, reference inputs, Prompt Enhance, or policy.
- Confidence and any unresolved questions.

**Status:** Initial entries captured from the user-provided `#news` history and server rules. No independent model tests are represented in this file yet.


---

## 4. Weekly community challenge history (user-provided Discord messages)

**Source and classification:** BetterWaifu admin announcements/results pasted by the user, primarily by `gero [BWAI]`. These are official challenge-format announcements and historical competition records, not technical prompt-engineering instructions. Dates below follow the Discord message timestamps as supplied. Some announcements/results may be missing between the excerpts.

### 4.1 Motion-themed challenge

- **Nov 25, 2024:** The NSFW weekly challenge theme was **Motion**. The announcement noted that the theme had recently appeared in `#prompt-of-the-day` and invited participants to reuse any entry.
- **Dec 2, 2024:** Results were announced: U235 (1st), Gundog-218 (2nd), and !SirRel! (3rd).
- **Interpretation:** This establishes that BWAI used “Motion” as a visual challenge theme and that related Prompt of the Day material may exist. It does **not** provide the actual winning images, prompts, animation instructions, or evidence about how to describe motion in a video model.
- **Follow-up evidence needed:** Retrieve the original Motion Prompt of the Day and challenge thread, including winning images and any accompanying prompts, if available.

### 4.2 Sequence/story challenge format

- **Apr 14, 2025:** The NSFW challenge theme was **Sequence**. Participants were asked to submit **2–5 images**, which would be interpreted as a sequence/story.
- The SFW challenge used the same format with a **Summer** theme.
- Editing apps could be used to create comic panels/layouts, but judging was intended to focus more on **narrative/storytelling** than paneling or editing ability.
- Participants could add text bubbles to images or one caption per image.
- The deadline was stated as Apr 13, 2025, midnight EST, which appears inconsistent with the Apr 14 announcement timestamp; preserve this as a source-date inconsistency rather than silently correcting it.
- **Apr 28, 2025:** Results for Challenge #35 were announced. The winning entries are referenced in the original Discord thread, but their images/prompts were not included in the pasted text.
- **Interpretation:** This is a useful official example of evaluating multi-image narrative continuity. It supports testing character, setting, action, and cause/effect continuity across sequential frames. It is not direct evidence of video timing, motion syntax, or audio synchronization.

### 4.3 Challenge-format and production-process observations

- Weekly challenges commonly separated SFW and NSFW themes and allowed use of any AI tool in many 2024–mid-2025 announcements.
- In several early announcements, entries were limited to three per category. From the Apr 14, 2025 Sequence challenge onward, the supplied announcements describe 2–5 images per challenge; Apr 30 and later messages repeat the 2–5 image allowance.
- **Dec 5, 2025:** Challenge #44-era announcement explicitly allowed human editing/paintover and three submissions per challenge. This is a production-process permission, not a prompt-engineering rule.
- Themes across the supplied history included liquid, cars, unconventional position, surprise, threesome, utopia, public indecency, rise, monster girl, post-apocalyptic, skintight, perspective, Halloween/horror, light & darkness/voyage, RPG/frontier, harem/farm, heroes & villains/feast, motion/festival, water/foreshortening, masquerade/under the sea, Christmas/snow, gym/workout/fire, torn clothes/epic, implied sex/steampunk, employee/worker/wide shot, Disney/sports, after-sex/country, dark/dim light, creatively censored/gender bender, BDSM/404-page illustration, sports, slime/armor, silhouette/styles+ocean, simulated/light, sequence/sequence+summer, selfie/perspective, tanlines/abstract, through-clothes/Arabian Nights, glowing/glitch, vibrator/sky, cyberpunk, music, video games/Soulsborne, winter/extreme sports, mismatched characters/racing.
- Some announcements/results in the supplied paste have missing or ambiguous dates, gaps in challenge numbering, or apparent timestamp/deadline inconsistencies. Treat this as a partial archive, not a complete chronology.

### 4.4 What this material does and does not tell us

**Useful for our prompt-generation work**
- Add a **multi-frame story-continuity evaluation** to our eventual test suite: 2–5 frames, one coherent narrative, with captions/dialogue optional.
- Consider separating visual-theme compliance from narrative quality when reviewing generated sequences.
- Search the original `#prompt-of-the-day` and challenge threads for the actual Motion and Sequence entries; the text announcements alone are insufficient to reverse-engineer successful prompts.

**Not established by this material**
- No winning prompt text or image attachments were included in the pasted excerpts.
- No reliable syntax for motion verbs, temporal connectors, camera movement, shot transitions, sound effects, dialogue timing, or music synchronization is demonstrated.
- Challenge winners and prize allocations are not evidence that a particular prompt technique caused success.
- Challenge themes are not a substitute for current server rules; use the separate compliance section above.

**Evidence rating:** High confidence for the challenge formats and stated rules as transcribed from admin posts; low/no confidence for any inferred prompt technique because the actual entries and prompts are absent.


---

## 5. Community feature suggestions and workflow discussions (May–December 2026)

**Source:** User-provided Discord message excerpts. The channel name was not included in the paste, so this is recorded by content rather than guessing a channel.  
**Evidence classification:** Primarily community suggestions, with some admin/helper replies and user-reported experiences. Suggestions are not proof that a feature was implemented unless an admin explicitly confirms implementation.

### 5.1 Directly relevant to prompt construction and character continuity

- **May 6, 2026 — Anima reference-image suggestion:** A user requested reference-image support in Anima prompting to reduce the amount of manual tag prompting. This is a feature request, not confirmation that Anima supports reference images.
- **May 10, 2026 — reference-pose and reference-face suggestion:** A user asked for more specialised reference controls, specifically pose and face references. No implementation confirmation appears in the supplied excerpt.
- **May 24, 2026 — tag discovery and autocomplete:** Users requested a searchable tag overview organised by categories (for example, face/emotion or demi-human), a larger autocomplete suggestion limit than 30, and alphabetical sorting as an alternative to popularity-based sorting. These are image/tag workflow requests, not motion syntax.
- **Nov 11, 2026 — multiple-character prompting:** A user requested separate prompt areas for a second character in the same image. This identifies a practical weakness in single-prompt character separation, but does not establish that separate prompt fields exist.
- **Nov 18, 2026 — negative-prompt snippets:** A user proposed attaching a negative-prompt snippet to a normal snippet so that using the positive character/feature snippet automatically injects its associated exclusions. The example was constraining a dragon's horn style when image-reference support is unavailable. This is a useful design concept for reusable prompt modules, but it remains a suggestion in this excerpt.
- **Dec 7, 2026 — helper advice for OC consistency:** A helper suggested putting the complete original-character description into a saved snippet, then prompting only the action the character should perform. The helper said this should theoretically avoid having to describe the OC again each time. This is community/helper advice, not a controlled consistency test.
- **Nov 2–3, 2026 — character/model mismatch:** A user reported a character generating with incorrect ears despite using a model character prompt. A helper explained that character lists are controlled by model creators and may be stale; they suggested trying other model variants, restoring the franchise name in the prompt, and using a character sheet as a reference image with SeeDream. An admin separately said newer Anima models seemed better at artist tags in their own experience. These are model- and character-specific community observations, not universal rules.
- **Nov 9–10, 2026 — SeeDream reference ordering:** Users requested a recently-used reference-image list and the ability to drag reference images to change their order/number. This indicates that reference order and selection workflow matter to users, but the excerpt does not prove that changing order changes model weighting or output.
- **Dec 6, 2026 — character-sheet workflow suggestion:** A helper suggested asking another AI to produce a natural-language character description from a character image, then using Anima to recreate it; alternatively, create a character sheet with SeeDream and use that sheet as a reference image. Treat this as an unverified workflow idea requiring controlled comparison.

**Prompt-system implications to investigate later**
1. Support reusable character identity blocks/snippets separately from per-shot action instructions.
2. Consider optional paired positive/negative snippet modules for recurring character or anatomy constraints.
3. For multi-character scenes, explicitly label each subject and bind each action to the correct subject; investigate whether the platform offers per-character prompt fields.
4. Treat reference-image order, role (face/pose/identity/style), and character-sheet usage as separate test variables. Do not assume they have distinct model-side semantics unless tested.
5. Keep model-specific character-library freshness separate from prompt quality: an inaccurate base character entry may require explicit corrective description or a different model.

### 5.2 Video and motion-related user observations

- **May 11, 2026 — video history thumbnails:** A user requested displaying a representative frame from each generated video in private statistics/history to make videos easier to identify. This is a library/UI request, not a generation technique.
- **Nov 12, 2026 — BWAI Spicy video cost:** A user liked Spicy videos but considered them expensive and suggested a lower-quality, cheaper mini version. This is pricing/product feedback, not evidence about video quality or prompt performance.
- **Nov 15–16, 2026 — comic continuity question:** A user asked how to maintain continuity in a BWAI comic. A moderator redirected them to a more relevant prompt-craft channel, but no actual continuity answer was included. This is a lead for further channel research, not a resolved technique.
- **Nov 15–16, 2026 — Seedance vs MiniMax comment:** A user said MiniMax made many face errors during motion and cost more, while Seedance 1.5 had been good for simple animation without face morphing; they also said MiniMax followed instructions well. This is a single user's subjective comparison with no clips, prompts, settings, or repeat tests. Record as a hypothesis to test, not a model ranking.
- **Dec 20, 2026 — MiniMax H3 duration request:** A user asked whether the maximum video duration could be extended to 30 seconds. This is a feature request and does not confirm current or future duration limits.
- **Dec 18, 2026 — video challenge previews:** A user requested a video indicator on challenge preview cards so video entries are distinguishable from still images. This is UI feedback only.

**Motion-research implications**
- Face identity stability during motion is a specific evaluation dimension worth adding to model comparisons (alongside instruction adherence, motion naturalness, and temporal consistency).
- Simple animation and complex action should be tested separately; one user's report is not enough to conclude that a model is better for either.
- Comic/story continuity needs dedicated research from the prompt-craft channel; the current excerpt contains the question but not the answer.

### 5.3 Prompt workflow, iteration, and asset organisation

- **May 14, 2026 — remix discovery:** Users discussed the visibility of the Remix control on Explore thumbnails. This may help discover reusable community prompts where remixing is enabled, but does not establish prompt quality or whether the original prompt is complete.
- **May 2026 — bookmarks and saved posts:** Users requested a separate save/bookmark function for other users' posts, distinct from likes, to retain useful examples without using likes as personal bookmarks. Later messages again requested easier access to saved examples.
- **Oct 29–30, 2026 — mobile settings friction:** A user described the many taps needed to reach settings and adjust custom aspect ratios on mobile. An admin then confirmed adding an unassigned-folder option, quick delete from the create-page context menu, and aspect-ratio selection directly on the mobile create bar.
- **Nov 9, 2026 — snippet edit history:** A user requested version history for snippets, limited to the latest 10 edits, to make prompt experimentation reversible without external version tracking. No implementation confirmation appears in this excerpt.
- **Nov 29–Dec 1, 2026 — global and local folder assignment:** A detailed discussion proposed keeping global auto-add folders while also allowing per-generation folder selection, with recreated images inheriting their original folder(s). One suggested combining global and local selections by union. This is an asset-management workflow proposal, not prompt syntax.
- **Dec 13, 2026 — custom folder ordering and bookmarks:** A user reported that auto-added images appeared at the bottom of a custom-sorted folder and requested a second bookmark type and custom bookmark colours. This may affect how prompt iterations and preferred outputs are tracked.
- **Dec 6, 2026 — MCP folder operations:** A user proposed folder-aware MCP tools for listing, creating, modifying, and adding/removing images from folders, plus folder selection in image/video generation and folder-filtered image listing. This is a user feature request, not confirmation of current MCP capabilities.
- **Nov 21, 2026 — post-generation text:** A user requested adding text and speech bubbles after image generation because some models do not handle text well. This may be relevant to comic production workflow, but it is not a video dialogue or audio-generation technique.

### 5.4 Platform capacity, queue fairness, and unrelated product feedback

- **May 5–7, 2026 — bulk generation limits:** Users and moderators discussed limiting simultaneous generation to protect queue fairness, including the effect of very large numbers of concurrent tabs/jobs on other users. A helper explained that the queue is a mix of model queues and users. This is operational context; it does not imply that opening multiple tabs improves throughput.
- Other discussions covered payment methods, daily rewards, notifications, moderation flags, profile covers, artist search, content filters, folder management, avatar rings, and general UI issues. These do not contribute directly to motion/sound prompt engineering and are not expanded here.
- **Dec 3, 2026 — regional payment and reward differences:** Users reported payment/reward availability varying by region. This is product-access feedback only.

### 5.5 Evidence boundaries and follow-up

**Stronger evidence in this excerpt**
- Admin confirmation that certain mobile create-page and folder-management UI changes were added (Oct 30, 2026).
- Helper's explicit snippet suggestion for preserving an OC description while changing only the action (Dec 7, 2026), classified as practical advice but not experimentally validated.
- Multiple users independently raised needs around reference-pose/face control, multi-character prompting, and reference-image ordering. This demonstrates recurring workflow pain points, not the effectiveness of a particular solution.

**Unverified hypotheses to test**
- Whether reusable character snippets measurably improve identity consistency across different actions/scenes.
- Whether face/pose/character-sheet references produce distinct benefits and whether their order matters.
- Whether MiniMax H3 is more instruction-faithful but less stable in facial identity than Seedance for comparable prompts/settings.
- Whether separating each character's description/action into dedicated prompt fields improves subject-action binding.
- Whether negative-prompt snippets reduce recurring anatomy/style errors without suppressing desired details.

**Do not adopt as established rules**
- Do not claim Anima reference-pose or reference-face controls are available based on the May suggestions.
- Do not claim a feature request was implemented unless an admin explicitly confirms it or the current UI is checked.
- Do not rank video models from the single Seedance/MiniMax anecdote.
- Do not infer that reference-image ordering changes model attention or weighting.

**Evidence rating:** Moderate confidence for the existence and wording of the community requests as transcribed; low confidence for performance claims and proposed prompting workflows because no paired prompts, settings, outputs, or repeat tests were supplied.
