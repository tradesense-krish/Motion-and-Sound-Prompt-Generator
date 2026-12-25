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


---

# SOURCE FILE: BWAI/README.md

> Original repository path: `BWAI/README.md` | Source blob SHA: `21abdd30988f8c89cdb94de50b87fb7eaa2bdcdd`

# BWAI — unified motion-prompt workflow

This private package includes two distinct skill folders under one parent.

- `skills/bwai/`: original Motion Prompt Director; includes personal video evidence.
- `skills/bwai-prompt-builder/`: source-based Prompt Builder and default package router, with source notes and pinned upstream archive link.

Default package workflow (owner decision, 2026-12-15): read both methods, apply their complementary knowledge internally to the same reference and action, and deliver ONE copy-ready English motion prompt. Separate methods or independent A/B comparison remain available on explicit request only. Keep empirical logs and source-derived notes distinct. Compare original and enhanced prompt text, test the enhanced text unchanged, and audit the resulting clip before recording new evidence. No other toolkit, provider, MCP server or GitHub account is required to write a prompt. No personal media or credentials are bundled.

The upstream repository is linked rather than redistributed; no explicit license was identified. Unified routing requires new-chat verification. No paid model test has been conducted for this change.

Default model for experiments: BWAI Spicy. The Director automatically records user-submitted test-video findings in its model-specific references when editing access is available. Spicy 2 stays separate. Historical generation evidence logs remain unchanged in this release; support-reported guidance is kept separately and is not counted as a model test.

BW-T09 (2026-12-15): additional Spicy evidence is in `skills/bwai/references/BWAI-Spicy/BW-T09.md`; the unified router reads it alongside the unchanged historical experiment log. Natural follow-through and stationary-contact fidelity are assessed separately. No new generation test is implied by this evidence-only update.

BW-T10 (2026-12-15): `skills/bwai/references/BWAI-Spicy/BW-T10.md` records partial contact improvement, insufficient primary movement, and the distinction between contact continuity and rigidity. The unified router reads both supplements; no causal or performance claim is established.

## Release note — 1.4.3 (2026-12-25)

Added `skills/bwai/references/PROMPT-ENHANCE-GUIDANCE.md` with BWAI support's shared Spicy / Spicy 2 explanation of Prompt Enhance, its inputs, motion-writing rules, approximate timing/count limits, and the pre-generation text audit. It also records how this affects our reusable-movement study and distinguishes Prompt Lists from a verified motion library. The guidance is classified as support-reported, not a generation experiment; the Spicy and Spicy 2 experiment logs remain separate. Both the Motion Prompt Director and Prompt Builder now route through this reference.


---

# SOURCE FILE: BWAI/SKILL.md

> Original repository path: `BWAI/SKILL.md` | Source blob SHA: `72f8e544fb8620d1b9ecc91ca88c54b679dc5541`

---
name: bwai
description: Use when writing, refining, or auditing BetterWaifu BWAI Spicy or Spicy 2 image-to-video motion prompts, including character identification, hand and head movements, multi-person choreography, speed, scene locks, and reference-video review.
---

# BWAI Motion Prompt Playbook
Version 0.1.3 | Evidence reviewed 2026-12-08 | Personal reference, not vendor documentation

## Fast path — when the owner types @bwai
Read this file first, then inspect the actual reference image and requested motion. Return one concise, copy-ready English motion prompt in continuous prose, not a numbered prompt or multiple versions. Default to prompt-only; no generation, credits, or external upload. Use only authorized references and non-sexual, consensual actions. Do not invent actions. Treat Spicy and Spicy 2 as separate model versions; the exact version used in the two tests below was not recorded. Do not claim model-specific equivalence or limits without evidence.

## Prompt recipe
Single shot/camera behavior → uniquely identified actor → current body-part location → precise motion, direction and destination → simultaneous or sequential actions if requested → speed and endpoint → audio if requested → appearance and scene preservation. A short localized motion needs only the target actor, action and relevant locks; a complex group entrance needs more blocking detail. Use the actual selected duration and aspect-ratio settings, not contradictory text. Do not restate an entire reference image when only one action is requested.

- Identify actors by distinctive clothing color, screen position, posture and visible landmarks: e.g., the kneeling man in the white shirt at lower screen-right. For multiple similar shirts, add hair, posture and position. Screen-left/right always means the viewer's frame. If anatomical left/right is necessary, say "his own right hand" and add an unambiguous visible starting landmark. If obscured or ambiguous, name the visible hand by its location instead of guessing. This follows toolkit C26: frame-relative anchors take priority.
- Distinguish head rotation, head tilt, nod, gaze shift, jaw movement, shoulder rotation, torso rotation, elbow flexion, wrist rotation, reaching, grasping and releasing. Choose the simplest precise verb and state which other body parts stay fixed. Avoid demanding that a joint move while also locking every part of the same limb.
- For hand movement, name the hand's initial contact, release if necessary, path, final contact and whether it holds or returns. Preserve fingers and hand ownership. Example: "gently lifts his own right hand from his raised knee, brings it to his shirt collar, and holds it there." Do not create additional gestures or reactions.
- For simultaneous motions, identify each actor separately and link with "at the same moment" or "simultaneously"; use "then" for sequence. Keep the requested movement budget plausible. No evidence that arbitrary four-person independent choreography will always succeed.
- Speed preference: "at a brisk, controlled natural pace" or "swiftly and smoothly"; smooth describes continuity, not speed. Natural acceleration/deceleration, no slow motion, rushed or jerky gestures. "Rapidly" implies very fast movement. Wording is a recommendation, not an isolated tested control.
- Settle into a defined endpoint and hold through the final beat when requested. A fixed camera means no zoom, pan, tilt, cuts or crop drift. When zoom is requested, specify direction and extent and do not also demand a fixed camera.
- Audio: if requested, use a short explicit sound sentence (e.g., faint footsteps and fabric rustle; no speech or music). Match actual setting (garden = outdoor ambience, not indoor room tone). If no audio direction was given, do not invent dialogue, music or sound.

## Reusable scene lock
"Preserve everyone's original facial identity, facial features, face size, hairstyle, skin tone, age appearance, body shape, size, build, proportions, relative height, clothing, fabric, embroidery, coverage and accessories. Keep all unrequested poses, expressions and hand placements unchanged. Only the specified movement occurs, with natural anatomy and realistic hand contact. All other people and background elements remain stationary. Preserve the original background, lighting, shadows, colors, depth of field, camera angle and framing. No morphing, resizing, wardrobe changes, extra fingers or limbs, duplicated people, flicker or unintended motion."
Adapt only the conflicting clauses when the owner explicitly requests camera, posture, expression, background or other changes. Do not freeze motion necessary for a natural requested action.

## Worked copy-ready example (safe localized movement)
The kneeling man in the white short-sleeved shirt and beige trousers at lower screen-right briskly and smoothly lifts his own right hand, currently resting on his raised knee, brings it to his shirt collar and holds it there. His head, torso, legs and other hand remain in their original positions. All other people remain still. Preserve original faces, facial features, body sizes, proportions, hairstyles, outfits, accessories, poses and background; natural anatomy and realistic hands. Fixed camera, unchanged framing and lighting, no additional gestures or morphing.

## Evidence ledger — two real outputs
Sources: owner-supplied composite-reference I2V videos and exact prompts in the 2026-12-08 BWAI chat. Media stays with the owner; do not commit personal images or clips. FFprobe and frame inspection performed in chat; SHA-256 fingerprints below identify exact source clips. Both contain audio. Exact provider version, model parameters, seed, credit cost and input dimensions were not independently verified. The second prompt states a 1900 × 1448 input and 1080 × 1920 output; that is a request, not measured input or output.

| Property | BW-01 | BW-02 |
|---|---|---|
| Source | wxeNNsisM6.mp4 | yqDx6Z9Rxe.mp4 |
| Actual video duration | 5.000 s | 2.000 s |
| Actual frame dimensions | 670 × 512 | 670 × 512 |
| Frame rate / frames | 30 fps / 150 | 30 fps / 60 |
| Prompt structure | Continuous descriptive prose | Long structured instructions |
| Prompt duration | 5-second job (no explicit duration in supplied prose) | Explicitly 5 seconds despite selected 2 s |
| Audio mean/max (FFmpeg volumedetect) | -51.8/-28.8 dB | -23.5/-11.5 dB |
| Visual samples | 10 at 0.5 s, 0–4.5 s | 10 at 0.2 s, 0–1.8 s, plus endpoint |

BW-01 SHA-256: da2cf6f912bb1fc33d7aa5eda1977dc92c5cf0d28ae9946fdf10cd93914922ee
BW-02 SHA-256: 58f7b6ffd85a22eb405c05d0b86b3d2e515482b72af2f8bc66b33a36977c27e7

### BW-01 — five-second continuous prose
Requested: eye-level gentle zoom-out; woman enters from left, blue and black shirts make room and lean in; white shirt assumes upright half-kneel; woman's left palm behind blue man's waist and right palm on kneeling man's shoulder; final close pose. Requested quiet footsteps, fabric, room tone and no music or speech. Observed: 0–1 s turn and approach; 1–2 s approach and white shirt starts lowering; 2–3 s group forms and kneeling; 3–4 s poses and hand adjustments; 4–4.5 s close group holds. The man lowers from standing rather than rises. Composite seam disappears as scene merges; not simply a zoom-out. Landscape output, not the requested portrait. Hidden hand contact, exact body/face fidelity, heights and individual sounds not verified. Audio is very quiet by measured level, not proof of silence or specific sounds.
Useful prompt phrases (used together, not individually tested): natural stride; ease apart; lean inward; at the same moment; upright half-kneel; arm slides behind; palm settles; hold the pose through the final beat.

### BW-02 — two-second output from a five-second structured prompt
Requested same general reunion with explicit 0–1.5 / 1.5–3.5 / 3.5–5 s timeline, exact appearance locks, 177 cm standing men and woman ≤174 cm, 9:16 Full HD, background unification, no additional gestures. Observed: 0–0.4 s head/body turn; 0.4–0.8 s approach and white shirt starts forward; 0.8–1.2 s approach and lowered kneel; 1.2–1.6 s reaching and arm adjustment; 1.6–2 s close group pose with woman turning toward camera. A residual vertical division/background discontinuity is visible in the final sampled view. The woman's final torso is angled rather than clearly front-facing; hidden waist-hand contact and exact height/identity locks not verified. Actual output 2 s, 670 × 512. The 5 s timeline was compressed in this run, not proof of a universal override mechanism. Audio content not verified by listening.

## Lessons: observation → recommendation → preventive check
- BW-L01 (observed twice): several coordinated actions occurred in one shot, including walking, turning, kneeling and arm adjustment. Use concurrent phrasing where appropriate; verify each person's actual action and endpoint. No evidence that complex independent multi-action requests always work.
- BW-L02 (observed once for conflicting duration): the 2 s output compressed a 5 s prompt. Match prompt timeline to selected duration; check ffprobe. A 2 s clip may reach a pose yet leave little hold time.
- BW-L03 (observed twice): portrait wording did not produce portrait output. Set actual UI aspect ratio/resolution if available, verify output dimensions; do not claim a text instruction guarantees 9:16 or Full HD.
- BW-L04 (observed in BW-01): wording "rises into a half-kneel" conflicted with the standing start and rendered lowering. BW-02 requested assuming a raised kneel, and also rendered lowering. Describe motion from visible start pose: "lowers into an upright half-kneel" for a standing man. Inspect start/end and avoid exact height claims unless scale calibrated.
- BW-L05 (observed difference): seam removed in one run but remained in the other. Prefer a clean unified starting image when possible (recommendation), and inspect full clip for seams, perspective and background drift.
- BW-L06 (unresolved): cannot rank long vs concise prompts, speed words or Spicy vs Spicy 2 from these tests. Duration and prompt structure both changed; no controlled A/B. Test one variable at a time with the same input/model/settings and repeat when authorized.
- BW-L07 (owner preference): concise prose, distinctive screen-relative anchors, exact requested actions, natural brisk movement, appearance preservation, frozen unrequested scene. Avoid long duplicate negative lists, conflicting camera locks and unnecessary model jargon.

## Practical duration starting points (judgment, not measured limits)
2 s: localized quick motion or short coordinated action; 3 s: several short coordinated gestures; 5 s: multi-person movement with a hold; 8–10 s: more sequential movement; 15 s: extended choreography if provider supports it. Choose based on distance, complexity and endpoint hold. Confirm provider limits separately.

## Preflight and review
Before delivering prompt: identify actor and current body-part location, direction/destination, anatomical feasibility, explicit speed, compatible camera/scene constraints, actual duration, and appearance lock. Return the prompt only unless the owner asks for analysis. Never submit paid generation without separate authorization.
When a clip is supplied: use ffprobe; inspect actual start, endpoint and intermediate frames (0.2 s for 2 s, 0.5 s for 5 s starting points); inspect ambiguous hands and faces at full size; measure audio separately, listen when available. Compare intended versus rendered, mark VERIFIED/REPORTED/JUDGMENT/HYPOTHESIS, and propose the smallest correction. Record new evidence as dated BW-L entries with problem, observation count, cause (confirmed or suspected), fix and check. Preserve original evidence; no silent overwrites.

## Provider updates and practical application — reviewed 2026-12-08

Source: https://betterwaifu.com/updates (official changelog, March–November 2026; checked 2026-12-08, supplemented by owner-supplied announcement text). These are **provider-reported capabilities**, not independent tests or a guarantee of prompt fidelity. Preserve separate evidence for Spicy and Spicy 2. Default to Spicy per owner preference; Spicy 2 only on explicit request. No private media, keys or paid calls are needed for prompt preparation.

### Motion-specific guidance and enhancer
- November 25: the provider says video enhancement uses model-tailored formatting; both BWAI versions emphasize movement and pace, whereas Seedance uses timed beats and reference identifiers. Do not copy Seedance syntax into BWAI as if supported.
- Owner-supplied Spicy interface guidance: the starting frame defines the scene; focus on movement and sound. For requested speech, quote the words, specify emotional delivery and spoken language explicitly (the tooltip reports Chinese as default). Do not add dialogue or incidental sound if not requested. This tooltip is Spicy-specific; Spicy 2 equivalence is unverified.
- Prompt recipe: camera if needed; distinct actor anchor; visible starting body-part position; action, direction and destination; pace; one defined endpoint/hold; relevant unaffected body parts and people; requested audio; compact appearance/framing lock. Use visible landmarks rather than guessing anatomical left/right. Do not require incompatible motion and stillness.
- Enhancement workflow: save exact original and enhanced text separately. Audit whether it adds actions, changes actor/limb/direction, drops preservation constraints, introduces camera or sound, changes repetition count or conflicts with selected duration. In an authorized enhancer experiment, use the actual enhancer output unchanged and record its lineage; do not silently repair it and call it raw. If it introduces an inappropriate or unauthorized action, do not submit that output. No automatic generation. Enhanced wording is not evidence of better video adherence.
- Proposed neutral benchmark (not a proven best prompt): fixed camera; one person moves the hand resting on their knee to their own collar, then holds; the other hand remains fixed and all people stay visible. Match the UI duration to the movement. Compare raw and enhanced versions on the same authorized reference, same model, same duration, resolution, camera and audio settings, seed if supported. Repeat when authorized. Score target, moving limb, path, endpoint, repetition count, bystander stability, identity/wardrobe, framing and audio separately. Preserve actual observed results and avoid causal conclusions from unmatched runs.

### Reference and reproducibility tools
- March 10: image-to-video with motion and audio; output and credit cost depend on settings. April 14: reference-video input and richer video metadata (including model, mode, aspect ratio, seed, audio and camera settings). July 10: image editing, improved reference-media/history handling and failure refunds. These are platform features; verify availability and semantics in the selected BWAI model before using them. A still frame cannot carry the previous soundtrack.
- October 17: 3D pose creator can export OpenPose and depth maps. Useful as a planning or source-image preparation aid; direct BWAI conditioning via these maps is unverified. Correct unclear poses and ambiguous hand placement in the authorized starting frame rather than assuming prompt wording can repair them.
- October 20: SeeDream 5 Pro/Flash image editing and reference features; subscribers may use up to eight reference images in that image model. October 20 concurrency: Free 1, Basic 2, Pro 3, Ultra 4 simultaneous jobs. Multiple jobs improve throughput, not adherence; do not queue paid experiments without approval. Use image preparation only if appropriate, preserve identity and coverage, and verify model pricing before use.
- November 24: image generation presets retain model and supported settings; prompt optional. Do not assume video settings, seed or BWAI presets are supported. History tagging/folders aid organization. Prompt Lists and Turbo Run are useful for controlled variants only if the selected video interface supports them; avoid automatic batches or random variations for controlled tests.
- HD enhancement/upscale is post-processing, not a way to restore incorrect gestures, poses, faces, or clothes; check BWAI eligibility, actual cost and output dimensions before use. Verify raw video first. Anima/SDXL image tags, artist/style prefixes and image-model sampler/CFG settings are not established BWAI I2V controls.

### API, credit safeguards and account features
- September: subscription-based developer access/MCP, personal keys and usage logs. November 24–28: developer console model/pricing catalog, documented image/video/upload/upscale functions, webhooks, daily credit caps and allowed-model restrictions. Provider reports `enhance_prompt: true` for image/video generation and MCP; standalone preview/free enhancement, exact response schema and BWAI model IDs remain unverified. Consult the current console/OpenAPI documentation before integration; never guess IDs or assume the API exposes an enhancer-only endpoint. No live paid API call or upload is authorized by this reference.
- November 28: credit packs of 300, 1,000 or 5,000 include a renewable 30-day Basic-feature pass (no recurring subscription required), including audio video access, two concurrent jobs, permanent history and full-quality downloads. Subscription discounts, daily claims and credit caps can affect economics; confirm current prices and eligibility before buying. Never purchase or spend credits automatically. Refund announcements refer to technical failures; a successful but inaccurate generation is not established as refundable.
- October 22: recurring community challenges with announced prize credits (1,200/800/400 for first/second/third). Halloween was a historical theme, not a current event. Treat this as optional account information only; do not post private references, enter contests or publish work without authorization. Browsing filters affect display rather than motion generation. Profiles, berries, cosmetics, messaging and ranking do not establish prompt-quality improvements.

### Evidence classification and review checks
Vendor announcement = REPORTED; actual inspected output = OBSERVED; proposed workflow = HYPOTHESIS/JUDGMENT. A newer model is not necessarily more accurate. No current model limits, exact BWAI credit rates, standalone enhancer API, pose-map support, reference-video support, or seed reproducibility are established by the above announcements alone. Verify in current UI/docs; test only with consent and separate credit authorization. Keep the independent installed Prompt Builder and Motion Director methods separate. This appendix updates the GitHub reference only; it does not update installed plugin versions.

## Latest study protocol — reusable motions and Prompt Lists (2026-12-08)

Owner direction: always work from the latest available knowledge, not yesterday's assumptions. Read the latest repository version and model-specific experiment records before each new BWAI task. Incorporate newly supplied provider guidance and reviewed experimental findings during the same workflow; preserve prior observations and their dates, distinguish new evidence from hypotheses, and verify saved changes. If live sources or write access are unavailable, state that limitation. Do not confuse a fresh repository read with local git synchronization or an installed-plugin update.

### Prompt Lists: reported mechanics and boundaries
Source: owner-supplied BetterWaifu November 25, 2026 changelog, https://betterwaifu.com/updates. Create a named list in Prompt Library > Lists, add text items, and insert its #keyword into the prompt. The announcement describes one list per prompt; In order advances through items per generation, Random selects one item, Restart resets to the first, and the editor allows selecting the next row. Turbo Run queues separate generations with a chosen count, starting point and optional shuffle. This is text substitution/variation, not a stored animation, motion-capture track, pose coordinates, a learned motion model or a sequence of actions in a single clip. Actual generation costs credits. Direct support for Prompt Lists inside BWAI Spicy video prompts remains unverified; check the interface before relying on it. If unavailable, maintain equivalent text snippets locally and paste the relevant one manually. Do not use Turbo Run or spend credits without separate authorization.

### Reusable Motion Library
Maintain two separate categories for each model: Experimental (unverified, partial or failed candidates) and Validated (repeatably successful within documented reference and settings conditions). A single successful generation is an observed success, not universal validation. Save the exact tested text, including actor and starting landmark, separately from an adaptable action template. Record original and enhanced wording, model/revision if known, reference identifier (no private media in Git), actual duration/resolution/seed if available, movement direction and destination, endpoint, bystander stability, identity/wardrobe/framing, result and observation count. Record scope of validation and failures; do not discard unfavorable results. Reusable neutral categories: head, gaze, hand/finger, arm, shoulder, torso, leg, foot, step, posture, camera, pacing, endpoint and requested audio. No invented model tags or guarantees.

Potential comparison lists: #speed (briskly, swiftly, steadily, rapidly), #direction (screen-relative vs anatomical vs visible landmark), #handcontrol (limb selection and starting contact), #endpoint (one movement then stop/hold vs return), #stillness (global vs specific unaffected actors), #preservation (compact vs detailed), #camera, #sequence (concurrent vs sequential), #sound. These are candidate experiments, not already validated controls. Use one variable per matched comparison; keep the rest of the prompt, reference, model, selected duration, resolution, audio/camera and seed where supported constant. Keep Prompt Builder and Motion Director independently authored; compare either separately and record actual prompt lineage.

### Current-reference positioning protocol
A saved phrase normally describes motion relative to the current starting image, not the scene where it was first tested. This is an expected consequence of text prompting and the Spicy interface's starting-frame guidance, not an experimentally proven guarantee or a stored spatial transformation. If a person has already stepped backward and that new frame is supplied, a relative step instruction is intended to start there; no automatic reset to a historical position is implied. The model can still drift, choose a wrong limb or reconstruct a different pose. A prior frame, fixed world landmark, or original-position reference must be explicitly provided if required and supported.

Examples (illustrative only):
- Relative: "Takes one small step backward from his current position, then stops and holds the new position."
- Current hand contact: "Lifts the hand currently resting on his raised knee and brings it to his own shirt collar, then holds."
- Current clip return: "Returns to the position and posture visible in this clip's starting frame." Do not use this if the intended destination is a different historical frame.
- Landmark-based: "Takes one small step toward the tree visible at screen-left, then stops."

Before reusing a snippet, inspect the new reference: actor, posture, anatomical laterality, visible contacts, screen orientation, available space, intended movement and endpoint. A previously tested knee-to-collar instruction cannot be reused unchanged if that hand is no longer on the knee. Adapt only what differs; record changed reference and adaptation as a new test. Avoid silently treating a transferred prompt as an already validated result. For continuation shots use the previous actual endpoint frame when appropriate; compare boundary frames for drift in face, wardrobe, framing, posture and hand placement. A still frame cannot preserve the previous clip's exact audio. Do not claim Prompt Lists or text ensure seamless continuation or repeatable physical motion.

### Current evidence snapshot (installed Motion Director log, reviewed 2026-12-08)
The installed Motion Director's model-specific log is newer than the earlier two unclassified tests above. Spicy is the owner-designated current model; exact model revision, provider submission logs and seeds are unverified. Summarized findings, not a replacement for the original experiment log:
- BW-T01: requested head-turn direction and approximate final hold observed, but some bystanders moved; precise angle not measured.
- BW-T02–T04: approximate full-body turns observed; repetition/overshoot, final posture, framing and visual fidelity were inconsistent. T04 largely stopped further rotation, but did not restore the full original pose. No isolated causal comparison.
- BW-T06: three-second clip showed approximately two turns rather than one, with group posture and visual-continuity failures. Longer duration does not establish better adherence.
- BW-T07 and BW-T08: two inspected hand-repositioning attempts moved the other hand while the intended hand remained at its starting landmark; bystander motion also occurred. Reference configurations differed, so this is not a controlled comparison. A correct hand movement may have been achieved in another owner-reported run, but no corresponding reviewed evidence is available here. Do not promote that movement to Validated until the exact prompt/settings and video are inspected.
- The enhancer can add unrequested motion, environmental details or sound, or alter locks. Review text independently of video outcome; do not claim enhancement improves adherence without matched trials.

Next neutral validation: compare the same reusable relative motion on an authorized original reference and a deliberately changed starting position; record whether the action begins at the new pose, retains other actors, reaches the new endpoint, and preserves appearance. This tests transfer, not a matched A/B of wording. No paid tests are authorized by this documentation.

### Standing freshness and evidence policy
At each BWAI research step, prioritize current user instructions, current model/interface settings, newest verified provider documentation when relevant, and the latest reviewed model-specific evidence. Preserve the existing historical ledger. Label facts REPORTED, OBSERVED, JUDGMENT or HYPOTHESIS; revise recommendations when stronger evidence contradicts them. Record new substantive findings promptly in the GitHub BWAI playbook or its model-specific references when authorized and access is available, then read back the exact committed content. Do not claim automatic ongoing sync, installed-plugin deployment or fresh validation without actually performing it. No private reference uploads, paid generation or unrelated changes.

## BMCC — BWAI Motion Control & Continuity System, experimental prototype (2026-12-08)

Objective: assemble short authorized, non-sexual I2V clips with accurate motion, identity, scene appearance and continuity. This is a lightweight text workflow built on the existing playbook, not a new provider model, animation engine, paid integration, or claim of improved adherence. Default BWAI Spicy; separate Spicy 2 evidence on explicit request. RIM/IAM/etc. are internal library identifiers, never send them as unsupported BWAI tokens. Use natural-language prose. Keep independent Director and Prompt Builder intact.

### Reusable modules
| ID | Function | Example or decision |
|---|---|---|
| RIM-H01 | Isolated head rotation | Turns only the head from its current orientation toward a specified visible direction, then stops. |
| RIM-H02 | Isolated head tilt | Tilts the head slightly toward a specified shoulder, without torso rotation. |
| RIM-E01 | Gaze shift | Shifts gaze toward a specified visible landmark without turning the head. |
| RIM-A01 | Hand lift | Lifts the hand currently resting on the identified landmark, bends the elbow naturally, reaches the specified destination and holds. |
| RIM-A02 | Arm extension | Extends the specified arm toward the identified target; allow necessary joint motion. |
| RIM-A03 | Hand lowering | Lowers the specified hand to the requested resting point and holds. |
| RIM-L01 | Backward step | Takes one small step backward from the current position, then stops and holds. |
| IAM-H01 | Visible-face transition | When the requested choreography allows, turns through a clearly visible front or three-quarter face orientation; choose an identity-accurate continuity frame. |
| RPC | Relative position control | Bind action to actual current start pose and scene, never old test coordinates. |
| MIC | Motion isolation | Lock unaffected regions, allowing joints essential to the requested movement. |
| EPC | Endpoint control | Define one action, stop and final hold; avoid contradicting the selected duration. |
| CCL | Character continuity lock | Keep other people visible in their existing positions and preserve unaffected poses, identities, clothing and expressions. |
| FCP | Frame continuity protocol | Inspect boundary frames; select a clean continuation frame and trim preceding clip to it if appropriate and authorized. |
| PAL | Photographic appearance lock | Preserve original exposure, brightness, contrast, saturation, white balance, natural skin tones, shadows, sharpness and photographic texture; no stylistic enhancement. |
| PLE | Prompt List experiments | Compare one text variable per matched run; verify actual video UI supports lists, otherwise use manual snippets. |

All new motion snippets and IAM/PAL clauses are Experimental until tested. IDs and criteria are proposed internal conventions, not official model syntax. A single observed success is not a validated movement. Use a proposed minimum of three successful matched repetitions as a preliminary validation threshold, document failures and actual settings, and separately test transfer to a changed reference. No universal guarantee follows. Never claim past exact identity or invisible body contact is verified by a hidden face or occluded limb.

### Build a prompt from modules
1. Inspect authorized current start frame. Identify target by clothes, screen position and posture; map visible limb contacts, actual head orientation and other people.
2. Select a relevant RIM, bind actor/start/direction/destination; adapt to current image. Add MIC, RPC, EPC, CCL and PAL only as needed. Use IAM only when compatible with the user's requested motion. Never introduce extra motion to force facial visibility without the user's approval. If there is no face in the frame, text cannot reliably restore the missing identity.
3. Render one continuous prompt: camera (if requested), actor, motion from current pose, pace, stop/hold, unaffected actors, requested sound and compact visual preservation. Do not output internal IDs, placeholder fields or contradictory locks. Preserve original/enhanced text separately; raw enhancer experiments follow existing workflow.
4. Review the rendered clip before chaining. Check actual start, intermediate and ending frames against intended movement, bystanders, identity, clothing, composition, exposure/color and final posture. Score each separately as pass/partial/fail/unobservable; do not score unobservable face identity as pass. Reject wrong-limb, extra repetition, lost person or identity drift as a complete motion success.

### Five-second clip continuity decision
- If the required endpoint has a clear, correct face and continuity is intact, use that endpoint as next source frame if supported.
- If the endpoint is corrupted and a suitable earlier frame preserves the intended transition, select the last accurate frame, trim the clip at exactly that frame and use it to start the next. Do not cut away a required movement without approval.
- If the requested endpoint genuinely hides the face, preserve choreography rather than invent a camera-facing turn. Use a consented, identity-accurate matching reference prepared separately for a subsequent visible-face shot if feasible; or use a cutaway/edit/longer shot if appropriate. Compare boundary pose, body placement, clothing and background. Correcting a still is not guaranteed seamless continuation, and a still does not carry original audio.
- If a face is already wrong, stop propagation; refer to authorized clean identity reference (front/three-quarter/profile views if available) for still preparation or choose an earlier correct frame. Do not imply that a reusable turn prompt can recover missing facial data.
- Keep per-clip provenance (source frame identifier and timestamp, clip duration, model/settings, exact prompt and enhancer output, desired vs observed result) and note any edits. Do not upload personal references to GitHub.

### Dry-run acceptance cases (text/workflow only, no generation)
A. A subject already one step farther back receives RIM-L01: current-relative step; no reference to prior historical coordinates.
B. An authorized reference shows a seated person with a hand on a knee: RIM-A01 uses that visible starting contact and requested destination; other hand locked; if contact changed, adapt or reject stale wording.
C. A requested right-to-left head turn with visible front-facing transition: IAM-H01 may preserve a visible orientation during the turn, without demanding an extra turn or reversing direction. If final face is deliberately hidden, do not claim exact face can be restored.
D. Clip ends with changed face/brightness: do not automatically chain bad endpoint; inspect earlier frame or corrected authorized reference; PAL states original photo appearance, not an assurance of success.
E. Single turn overshoots or repeats: EPC defines one turn and hold; mark repetition and endpoint failures independently; no new paid test without approval.
F. Prompt Lists unavailable in video box: use ordinary text snippets; no fictional macro expansion or automatic batching.

### First controlled live test proposal (requires separate credit authorization)
One authorized neutral image, same model, selected 5 s duration, settings and seed when available; choose a simple head turn or hand-to-own-collar gesture. A: base prompt with standard locks. B: same prompt plus PAL only, for a photographic appearance comparison. For motion-wording comparison, keep PAL identical instead and change exactly one motion phrase. For IAM/continuity, conduct a separate chained-clip experiment comparing a clean-face boundary against an obscured boundary; different reference frames are a deliberate variable, not a matched prompt test. Compare intended action, correct limb, repetition, endpoint, all people visible, identity where observable, wardrobe/framing, brightness/contrast/color and sound. Record no paid experiments as executed until actual clips are available and inspected. Prompt List support remains unverified. No new credit spend, private uploads, or installed-plugin modifications are authorized by this prototype.


---

# SOURCE FILE: BWAI/SYNC-STATUS.md

> Original repository path: `BWAI/SYNC-STATUS.md` | Source blob SHA: `080570f2f2617981258b5c9d49d7c358d52e82a3`

# BWAI synchronization record

Date: 2026-12-11. Source: published private ChatGPT BWAI v1.3.0, Director v1.3.0 (2026-12-11), Builder v1.0.0 (2026-12-08).

- Active Director and technical archive copied from the current release.
- Existing six unchanged skill/reference files compared byte-for-byte as returned UTF-8 content against the live plugin before this change.
- Package manifests and package README copied from current release.
- Master prompt is a standalone consolidation, not a byte-exact copy of prior chat prose.
- Historical root-level BWAI/SKILL.md, December 10 technical findings, restricted inventory and existing evidence remain untouched.
- Technical archive: 13 clips, 3,690 frames, 2,852 recorded measurement rows, 123.033 s; generation model unverified; not a verified Spicy success-rate dataset.
- Repository and plugin must be updated and checked separately. No private media, new generation or credits used.

Current release: https://chatgpt.com/plugins/plugins_6b17ae709c708191b0e761eca11013c3

## 2026-12-17 — release 1.4.2

Source: current private ChatGPT BWAI release 1.4.2 (`splugrel_6b214430b9c08191bbed582e4f3b5428`). Compared all 13 packaged UTF-8 files with GitHub main. 6 files differed and were synchronized; unchanged files and repository-only historical records were preserved. Active skills and manifests take precedence over archived master prompt. No local installations or model generations were performed.

- updated: `BWAI/.codex-plugin/plugin.json`
- updated: `BWAI/README.md`
- updated: `BWAI/plugin.json`
- added: `BWAI/skills/bwai/references/BWAI-Spicy/BW-T09.md`
- added: `BWAI/skills/bwai/references/BWAI-Spicy/BW-T10.md`
- updated: `BWAI/skills/bwai-prompt-builder/SKILL.md`

## 2026-12-25 — release 1.4.3 and BWAI support clarification

Source: user-provided BWAI support reply dated 2026-12-25, already incorporated into the active package files in this repository. This synchronization record documents the GitHub documentation alignment; it does not claim a new plugin publication or a new generation experiment.

- Confirmed the support clarification is recorded in `BWAI/skills/bwai/references/PROMPT-ENHANCE-GUIDANCE.md` as **SUPPORT-REPORTED**, not as a generated-video test or public technical specification.
- Confirmed the Motion Prompt Director (`BWAI/skills/bwai/SKILL.md`, v1.3.1) routes Prompt Enhance work for Spicy and Spicy 2 through that reference.
- Confirmed the Prompt Builder (`BWAI/skills/bwai-prompt-builder/SKILL.md`, v1.1.3) reads the same reference and audits actor labels, body parts, left/right and screen directions, while/then timing, action counts, stationary constraints, camera changes and invented movements.
- Support says Prompt Enhance uses model-specific instructions and works from the current starting image, prompt and selected clip length; it does not search a separate knowledge base.
- The practical rules documented are distinct visible actor labels, named body parts, one clear movement per beat, **while** for simultaneous actions, **then** for sequence, and explicit clarification of whose left/right is meant.
- Timing, joint angles and repetition counts are approximate. The enhanced text must be checked before generation; for short clips, remove optional movements and keep the camera still when no camera move is wanted.
- The eight-second blue/red example is preserved in the guidance reference as a support illustration, not a tested output.
- Spicy and Spicy 2 generation logs remain separate and unchanged. The support reply is not counted as a model test and does not establish identical behavior or a performance improvement across the two models.
- Updated the repository root README to release 1.4.3 and the current unified default package workflow. Historical experiment logs, archival playbooks, technical findings and restricted evidence records were preserved.
- No video generation, paid model call, media upload, or credit spend was performed.

## Verification

Verified after commit: the updated root README and this synchronization file were fetched back from GitHub `main`; both returned the expected release 1.4.3, 2026-12-25 support-guidance and unified-workflow content.


---

# SOURCE FILE: BWAI/plugin.json

> Original repository path: `BWAI/plugin.json` | Source blob SHA: `019e655188a6e44694d1c26c85ad32f71cc4165a`

{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "bwai",
  "version": "1.4.3",
  "description": "Independent personal BWAI Spicy and Spicy 2 motion-prompt writing and evidence review skill. Prompt-only; no external tools or generation dependencies.",
  "author": {
    "name": "Krish",
    "email": "eminem252life@gmail.com"
  },
  "extensions": {
    "com.openai": {
      "interface": {
        "displayName": "BWAI",
        "shortDescription": "BWAI motion prompts",
        "longDescription": "Write concise, natural-language image-to-video motion prompts with precise actor identification, anatomy, timing, continuity locks and lessons from real user tests.",
        "developerName": "Krish",
        "defaultPrompt": "Write a BWAI motion prompt for my reference image and requested action."
      }
    }
  }
}


---

# SOURCE FILE: BWAI/skills/bwai-prompt-builder/SKILL.md

> Original repository path: `BWAI/skills/bwai-prompt-builder/SKILL.md` | Source blob SHA: `cce00b2c99fd8c8ddf681c1fea1595b5f231da22`

---
name: bwai-prompt-builder
description: Default package router for every BWAI motion-prompt request. Combine the Motion Director's evidence-based guidance with the independent source-based anatomical and animation-beat method to deliver one prompt, unless the owner explicitly selects a separate method or comparison.
---
# BWAI Prompt Builder — unified package workflow
Version 1.1.3 | 2026-12-25 | Unofficial, independently authored reference adaptation.

## Scope and dispatch
This is the source-based method in the BWAI package, not a replacement for the original Motion Prompt Director. It requires no external tools or network access to write prompts. Read [SOURCE-NOTES.md](references/SOURCE-NOTES.md) for the source-derived field model and evidence limitations. Work only from the user's current reference and requested motion. Use authorized references and appropriate non-sexual, consensual actions. Never submit generation, spend credits, upload media or claim vendor validation.

Owner decision (2026-12-15): when the user selects the BWAI package or invokes @bwai for a prompt, the default is ONE unified copy-ready English prompt, using both skill knowledge bases. Read the sibling [Motion Prompt Director](../bwai/SKILL.md), its applicable model interface guidance and model-specific experiment log, the [cross-model Prompt Enhance support clarification](../bwai/references/PROMPT-ENHANCE-GUIDANCE.md), and the source notes. Use the Director's evidence-based constraints and the field method below internally together from the original brief/reference. For Spicy, also read the linked [BW-T09 supplementary experiment and lessons](../bwai/references/BWAI-Spicy/BW-T09.md) alongside the existing experiment log. Also read [BW-T10 — contact continuity versus motion amplitude](../bwai/references/BWAI-Spicy/BW-T10.md). These supplements preserve the historical log and do not apply to Spicy 2. The independent source notes and empirical evidence remain separate and unchanged; source-derived ideas are not experimental results. Do not return A/B variants by default. Explicit requests for Director-only, Builder-only, or independent comparisons override the default. A review or enhancer audit is not a prompt-writing task; follow the Director's review workflow without producing unsolicited rewrites.

## Independent field method
Internally record scene, actor, start pose, arm/hand action, torso/waist action, leg/foot action, movement, endpoint, camera (framing/angle/perspective/focus/movement), sound, and any extra direction. This field decomposition is inspired by the public prompt builder's animation function. Do not invent values to fill empty fields; derive them from the actual image or leave them out. Add head, eye, jaw and facial movement as separate fields when useful; these are our adaptation, not fields claimed in the source animation function.

For each moving actor, identify unique clothing, position, posture and visible contact. Separate actor-relative anatomy from screen-left/right; prefer a landmark if left/right is uncertain. Express start pose and each requested change in order, then final pose. Map simultaneous actions to a common beat and sequential actions to separate beats. A beat is a motion interval, not a new camera cut. For a single continuous shot, retain the same camera and scene unless instructed otherwise.

Maintain independent fields for camera and action: do not accidentally imply a camera move when the actor moves. Treat compatible pose and hand attributes as composable. Detect incompatible concurrent actions of the same limb, conflicting camera instructions, contradictory gaze and head directions, and duplicate instructions before writing. Preserve the person's current physical identity, proportions, wardrobe, background and non-target motions. If a requested action requires associated joint motion, allow those joints to move naturally. Use clear start and endpoint language; for a fast but controlled motion use brisk, natural pacing with smooth acceleration and deceleration. Do not add timestamps unsupported by the selected duration.

## Unified prompt construction and testing
1. Inspect the current reference and map relevant actors, visible starting contacts, moving and stationary limbs; explicitly mark occlusion or uncertainty internally. Do not infer hidden contacts. Use the user's requested direction and endpoint.
2. Use the field method to detect missing or contradictory motion instructions, then use the Director's model-specific guidance, terminology, pacing, natural anatomy, preservation and tested lessons to express the action. Default to Spicy unless Spicy 2 is requested. Prioritize motion and requested sound over redundant static scene description. Match timing to the selected duration, and do not imply untested remedies are guaranteed.
3. Deliver one compact natural-language prompt, with camera behavior, actor anchors, starting contact, action, direction, speed, endpoint, necessary stationary-body and bystander locks, requested audio and continuity constraints. Include explicit color preservation when relevant to the brief. Avoid speculative movement or added dialogue, repeated locks, invented special tokens and contradictory push/pull verbs. Keep the independent method available when explicitly requested.
4. If the user provides an enhanced prompt, compare it with the actual base prompt and flag added, lost or ambiguous instructions without silently rewriting. Specifically audit actor labels, body parts, left/right and screen directions, while/then timing, action counts, stationary constraints, camera changes and invented movements. Timing, joint angles and repetition counts are approximate. Preserve original and enhanced versions separately. The user tests the enhanced text unchanged, then supplies the resulting clip. Review real results and record eligible findings in the Director's model-specific evidence log according to its existing rules, with the prompt method labelled unified. Do not count a support reply as a generation test or claim the combined workflow improves generation until tested; matched comparisons are required for causal performance claims.

## Lesson BW-T09 — contact continuity versus natural follow-through
For authorized non-sexual motion, distinguish requested primary action, necessary joint movement and permitted natural secondary motion from explicit stationary contacts. Do not equate natural head/shoulder follow-through, subtle fabric movement or an appropriate laugh with a failure if the user accepts them. Preserve the existing stationary hand's contact and identify the active limb by its visible starting contact. Treat stationary-contact-first wording, elbow mechanics and short isolation tests as candidate remedies, not demonstrated fixes; BW-T07, BW-T08 and BW-T09 show recurring wrong-limb selection despite explicit instructions. Do not infer the cause or claim a success-rate improvement without matched controls. Audit the active limb, stationary contact, bystander contact, natural response, composition and audio independently. When earlier draft versions conflict with a corrected brief, record them as superseded and do not reintroduce their instructions.

## Lesson BW-T10 — contact preservation is not rigidity
For authorized non-sexual animation, evaluate primary action amplitude, relative contact continuity, natural joint articulation, secondary reactions and endpoint separately. Maintaining a contact is not equivalent to freezing its world-space position or the surrounding joints. BW-T10 retained contacts more clearly in sampled frames than BW-T09, but the intended primary displacement was not clearly achieved and the owner reported apparent rigidity. The cause remains unverified; avoid redundant or contradictory locks and treat simpler neutral isolation tests and natural joint motion as candidate checks, not proven fixes. Do not claim improved success rates from these two uncontrolled trials.

## Output style
Render one copy-ready English prompt using compact camera, actor action, endpoint, sound and continuity clauses. Example (illustrative, not a tested model template):

Locked-off tripod framing, no zoom or pan. The standing person in the blue jacket at screen-left lifts the hand holding the book, raises the book to chest level at a brisk, controlled pace and holds it there. The other hand and feet remain in their original positions, with natural elbow motion. Everyone else stays still. Preserve original faces, body proportions, clothing, lighting, colors and background. Quiet room ambience, no dialogue or music.

Use natural language for actions, not raw tag stacks, weights, or invented special tokens. The source uses weighted tags for static image prompt composition, but their effect in BWAI Spicy/Spicy 2 I2V is unverified. The public video workspace is disabled. Do not present source labels such as official as provider-confirmed compatibility. No model-specific performance or speed claim is established by the source code.

## Final self-check
Confirm the same original reference/brief was used, every requested actor has a unique anchor, intended start/action/endpoint are complete, no extra motion or conflicting fields remain, scene/identity are preserved, and exactly one copy-ready prompt is delivered by default. Keep source-derived guidance and empirical evidence distinct. Explicit separate-method or comparison requests remain supported. Do not modify the sibling skill, source notes, or external repository during routine prompt drafting.


---

# SOURCE FILE: BWAI/skills/bwai-prompt-builder/references/SOURCE-NOTES.md

> Original repository path: `BWAI/skills/bwai-prompt-builder/references/SOURCE-NOTES.md` | Source blob SHA: `43fcdfe57a32f106ae9e0ec1fb2cb25552d4c65b`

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


---

# SOURCE FILE: BWAI/skills/bwai/SKILL.md

> Original repository path: `BWAI/skills/bwai/SKILL.md` | Source blob SHA: `3273407edb92af53b7e2b40f8f7e0ffd9e78bb90`

---
name: bwai
description: Use when the user invokes @bwai or requests BetterWaifu BWAI Spicy or Spicy 2 image-to-video motion prompts, character identification, anatomical movements, choreography, speed control, scene preservation, or output review.
---
# BWAI — Motion Prompt Director
Version 1.3.1 | 2026-12-25 | Independent, unofficial personal skill.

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


---

# SOURCE FILE: BWAI/skills/bwai/references/BWAI-Spicy-2/EXPERIMENTS.md

> Original repository path: `BWAI/skills/bwai/references/BWAI-Spicy-2/EXPERIMENTS.md` | Source blob SHA: `72eee28fe9dc6e85f5e913b95e634b3c8ac54376`

# BWAI Spicy 2 — experiment log
Inactive unless explicitly selected by the owner. No model-confirmed Spicy 2 tests recorded. Do not transfer Spicy-specific findings as verified Spicy 2 behavior. Historical unclassified clips remain in ../EVIDENCE.md.


---

# SOURCE FILE: BWAI/skills/bwai/references/BWAI-Spicy/BW-T09.md

> Original repository path: `BWAI/skills/bwai/references/BWAI-Spicy/BW-T09.md` | Source blob SHA: `b6059f2332e6f915d67df2a6ec6347218bd17e42`

# BW-T09 — Wrong-limb selection during a natural two-person movement
Date: 2026-12-15. Private supplementary record; read alongside EXPERIMENTS.md. Prior records unchanged.
Model: BWAI Spicy per the session's default and intended test configuration; actual provider settings, selected model revision and submitted prompt lineage not independently verified. Unified prompt method, intended enhancer-unchanged test. No matched control or repeat.

## Provenance and measurement
- User-supplied video SHA-256: `4c662e6c835232824e1fd000c147a63394a47cbda9a5b674b9313ae59153e1c2`. Reference image SHA-256: `45a4874f275c9ccb562a8c1a6e2c4bcb8613067cea4c2390d90eb5d97d87b841`. The intended reference is available in the conversation; exact provider input is not independently verified. No media is bundled.
- FFprobe on the supplied file: video duration 2.000 s, 512 × 908 pixels, 30 fps, 60 frames. Audio stream present (2.000 s); sound content not verified by listening.
- Contact sheet reviewed at 0.00, 0.17, 0.37, 0.53, 0.70, 0.90, 1.07, 1.27, 1.43, 1.60, 1.80 and 1.97 s. Sampled visual observations, not a full-frame motion or identity measurement.

## Corrected brief and prompt lineage
The user corrected an earlier draft that transferred a stationary hand. The intended movement uses the arm already over the black-shirt man's shoulder to draw him closer; the hand on the blue-kurta man's cheek remains there. A playful laugh and natural secondary head/body movement are wanted; unintended contact changes are not. Earlier two-hand-transfer drafts and their enhancer text are superseded, not the intended test. The actual submitted text is not verified by provider logs.

Corrected unified base prompt, as provided in chat:
> Locked-off tripod framing, no zoom or pan. The woman in gold at center uses her existing hand on the gray-haired black-shirt man's shoulder to pull him closer toward her with a brisk, controlled motion while giving a playful, mischievous laugh. Her other hand remains on the blue-kurta man's cheek. The black-shirt man naturally leans toward her. All other characters retain their original poses and hand placements. Preserve exact faces, body proportions, clothing, original lighting, colors and background. Natural anatomy, no unintended movements or morphing. Quiet outdoor ambience with her audible laugh.

User-supplied enhanced prompt, intended to be tested unchanged:
> Locked-off tripod framing, no zoom or pan. The woman in the gold outfit at center tightens her grip on the shoulder of the gray-haired man in the black shirt and pulls him briskly toward her, her arm flexing with controlled effort while her other hand stays pressed to the cheek of the man in the blue kurta. The black-shirt man leans in with the pull, his shoulder rolling forward, his head tilting toward her as his expression warms; the men kneeling at her waist keep their hands in place, fingers steady against her skin, and the group's hair and fabric shift subtly in the outdoor air. She gives a playful, mischievous laugh, lips parting and shoulders shaking with it, and everyone stays silent otherwise with lips closed, only quiet garden ambience and her audible laugh on the track.
>
> Maintain exact character identity, faces, body proportions, clothing, lighting, colors and background from the starting frame, 5 people visible, natural anatomy, no morphing, clean visuals with no on-screen text or subtitles.

Owner clarified before the result: the man's natural inward movement, slight body movement and natural follow-through are desirable. These are not intrinsically failures. No evidence that any particular enhancer phrase caused the result.

## Sampled observed result
- 0.00–0.37 s: original group arrangement and visible starting contacts broadly maintained.
- 0.53 s: the woman's hand leaves the blue-kurta man's cheek; approximately 0.70 s it reaches the black-shirt man's shoulder. This is the explicitly prohibited hand transfer. Existing arm alone did not perform the specified isolated action.
- 0.70–1.27 s: the woman turns toward the black-shirt man, who responds with head/upper-body movement; some natural follow-through is visible. Correct isolated pull and final closer pose are not independently established.
- Around 0.90–1.27 s: white-shirt kneeling man's hand releases the starting contact and moves toward his raised knee; bystander-contact lock fails. Other subtle motions are visible.
- 1.43–1.97 s: group spacing and composition shift; the white-shirt man becomes increasingly cropped at the right edge. All identities and exact camera trajectory are not quantitatively verified. Do not attribute cropping to zoom or pan without evidence.
- Playful smiling expression visible. Audible laugh and exact laugh mechanics not verified.

Overall: primary motion/hand-contact fidelity failed; natural secondary motion partially observed and permitted. One observation of the corrected brief's intended run, no causal mechanism established. Similar general wrong-limb selection issue in BW-T07 and BW-T08; not a controlled comparison.

## Corrective guidance and next test (unvalidated)
1. Map moving and stationary limbs by their distinct visible starting contact before drafting; if the user's correction changes the brief, discard earlier incompatible hand-transfer instructions.
2. Consider stating the stationary contact first, explicitly describing the active arm's elbow mechanics and intended endpoint. Prior stationary-contact-first instructions in BW-T08 also failed; this is a hypothesis, not a proven fix. Prefer an isolated neutral limb movement or contact-maintenance test before combining more gestures.
3. Permit the requested natural joint motion, mild head/body follow-through and appropriate expression while separately locking specified contact points, non-target hand movements and framing. Avoid equating all secondary motion with errors.
4. Review the enhancer for active-limb, stationary-contact, and endpoint changes; keep prompt versions and actual reference selection separate. Test unchanged when the user chooses the established enhancer workflow; compare observed outcomes without inferring causality.
5. Audit the specific stationary contact at every sampled frame, active limb trajectory, target response, bystanders, final composition and audio separately. Do not claim a success rate or guaranteed improvement.


---

# SOURCE FILE: BWAI/skills/bwai/references/BWAI-Spicy/BW-T10.md

> Original repository path: `BWAI/skills/bwai/references/BWAI-Spicy/BW-T10.md` | Source blob SHA: `23edf25727f4ba4ccdf24943d1e09eaa59d2831e`

# BW-T10 — contact continuity versus motion amplitude
Date: 2026-12-15 | Model: BWAI Spicy (conversation-designated; exact provider revision and generation settings unverified). Unified method, enhanced candidate. Private evidence; no source media bundled.

## Provenance and measured output
Source clip: tg4W4BDk3W.mp4. SHA-256: f8c4a32b775c2e6e1a1f3b9c3f1fd41c3e96579102bade541e7c5629387461f0. FFprobe confirms 2.000 s, 512 × 908, 30 fps, 60 video frames; audio stream present, content not verified. Reviewed 12 sampled frames at frame indices 0, 5, 11, 16, 21, 27, 32, 38, 43, 48, 54, 59 (0–1.97 s). Exact provider submission and input lineage not independently verified. The submitted-in-chat base and enhancer emphasized uninterrupted stationary contact, an active arm movement, natural response, brief laughter, and continuity constraints. The enhanced version introduced a step and slight bounce. This is a neutral summary, not a reproduction of personal scene prompts.

## Observed findings
- Compared with BW-T09, the previously unwanted hand transfer is not seen in the sampled frames; the original upper-body hand contacts largely remain in place. Other contacts are broadly maintained but exact positions and hidden anatomy cannot be verified from samples.
- The intended primary displacement of the target actor is not clearly achieved. At approximately 0.70–1.27 s the central actor tilts the head backward, laughs visibly, lowers/bends the knees and then looks down. The target standing actor remains relatively upright; other actors change gaze/head orientation. The movement does not clearly establish the intended endpoint.
- Owner feedback: hands appear fixed like glue. Treat perceived rigidity as separate from contact fidelity. Audible laughter, exact hand contact forces, facial identity fidelity and frame-by-frame continuity are unverified.
- Outcome: partial improvement in contact retention, primary action not clearly achieved. Not a full pass.

## General lesson for authorized, non-sexual animation
Contact preservation is not the same as immobilizing a joint. Evaluate primary displacement, contact continuity, joint articulation, secondary reactions, endpoint, and naturalness independently. A stationary contact may move in world coordinates as its supporting actor moves; do not conflate relative contact with a global position lock. Avoid redundant or contradictory locks. In neutral benchmarks, compare natural joint articulation with stationary-contact wording, isolate a simple primary action before adding laughter or other secondary action, and verify both endpoints. Candidate corrections are hypotheses, not established solutions. One comparison with BW-T09 cannot establish the cause: prompts and stochastic generation may differ; no matched controls or seed records. Do not claim that the enhancer, repeated locks, or any particular phrase caused rigidity or that any new wording solves it. No additional generation requested or performed.


---

# SOURCE FILE: BWAI/skills/bwai/references/BWAI-Spicy/EXPERIMENTS.md

> Original repository path: `BWAI/skills/bwai/references/BWAI-Spicy/EXPERIMENTS.md` | Source blob SHA: `bf9c326c6561f8221a9f93499181a587a48a965c`

# BWAI Spicy — experiment log
Active model, per owner instruction 2026-12-08. All future tests default to this model. Model identity is user-confirmed; exact revision, seed, resolution settings and enhancer implementation are unverified.

## BW-T01 — isolated head rotation (2026-12-08)
Source QKP5WOX9fr.mp4; SHA-256 `6fdc496ff52402ca4db2e24ace347bd47032bebdcbf606f9f690d563e6218692`. Actual measured 2.000 s, 512 × 908, 30 fps, 60 video frames; audio stream present, content not verified. Eight frames re-inspected at 0, 0.27, 0.57, 0.83, 1.13, 1.43, 1.70, 1.97 s. Source clip not bundled.

### Original starter prompt proposed in chat
The kneeling man in the white short-sleeved shirt at lower screen-right starts facing the camera in his original kneeling pose. He turns only his head about 30 degrees toward screen-left at a brisk, controlled natural pace, then holds the final head position briefly. His shoulders, torso, arms, hands, and legs remain unchanged. All other people remain completely still. Preserve the exact faces, face size, facial features, hairstyle, body shape, body size, clothing, accessories, pose, posture, and background. Fixed camera, unchanged framing, no zoom, no pan, no extra movement, no morphing, no extra limbs, and no wardrobe changes.

### First enhancer output (user supplied; not known to have been generated)
Locked-off tripod framing, no zoom or pan. The kneeling man in the white short-sleeved shirt at lower screen-right turns only his head about thirty degrees toward screen-left at a brisk, controlled pace, his mustache and jaw shifting with the rotation, then holds that final head position for the remainder of the clip while his shoulders, torso, arms, hands and legs stay fixed. Everyone else holds completely still, the fabric of the gold outfit and the greenery behind them motionless. Quiet outdoor ambience with faint rustle of leaves, everyone silent with lips closed, no music.

Maintain exact character identity, faces, hairstyles, clothing, accessories, pose and background from the starting frame, five people visible, natural anatomy, consistent lighting, no on-screen text or subtitles.

### Latest enhancer output (user supplied immediately before generation; instructed to use unchanged)
Locked-off tripod framing, no zoom or pan. The kneeling man in the white short-sleeved shirt at lower screen-right turns only his head about thirty degrees toward screen-left at a brisk, controlled pace, his neck rotating smoothly while his shoulders, torso, arms, hands and legs stay fixed in their original positions, then he holds that final head position for the rest of the clip. Everyone else remains completely still, their poses and hand placements unchanged, the garden foliage behind them shifting only faintly in the breeze. Quiet outdoor ambience with distant birds and soft leaf rustle, everyone silent with lips closed, no music.

Maintain exact character identity, faces, hairstyles, body shapes, clothing, accessories, poses and background from the starting frame, all five people visible, natural anatomy, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text or subtitles.

The chat included intermediate assistant rewrites; exact enhancer input for each rewrite is not confirmed. No unenhanced control clip was generated. The latest enhancer output is the stated intended generation prompt, not independently verified from provider logs.

### Observed result
- Correct target and screen-left head direction; clear turn between sampled 0.57 and 0.83 s, orientation largely held thereafter. Rotation appears greater than requested, but no calibrated angle measurement; exact 30 degrees unverified. Target torso and limbs largely maintain position.
- Other actors not completely motionless: standing blue-shirt man closes eyes and turns inward, red-shirt man changes head angle, central woman's expression shifts subtly. Camera framing and wardrobe broadly consistent; five people remain visible. Exact identity fidelity and precise hand stability not established by these samples.
- Partial pass for isolated movement. Added sound cues not verified by listening; foliage motion not isolated.

### Lessons and next checks (one observation, not a universal rule)
1. Clothing plus screen-position actor anchor and directional head-turn instruction are compatible with successful targeting in this run. Keep as candidate wording, not a proven causal optimization.
2. A global stillness instruction did not fully prevent bystander head/expression movement. Future controlled tests can compare explicitly locking each non-target actor's head/gaze/pose against a global lock. Do not assert this remedy works until tested.
3. Requested numerical angle is not verified; evaluate direction and approximate extent separately. Consider visual orientation target in later matched tests.
4. Enhancer added camera vocabulary, neck mechanics, environmental and audio directions. Review additions against original intent without rewriting repeatedly; distinguish what was added from observed outcome.
5. Hold endpoint was largely achieved. Assess final hold and non-target movement independently. Retain 2-second experimental duration until user changes it.


## BW-T02 — full-body turn and return (2026-12-08)
Model: BWAI Spicy (owner-designated model for this session). Reference changed to previous shot's final-frame screenshot, IMG_4891.jpeg. Source: ippKpzWovM.mp4; SHA-256 `2a67a9c73cf77fa64aba0a659aee1de02a596a58bcb7d6efcb405ea904b478a1`. Measured 2.000 s, 512 × 902, 30 fps, 60 frames; AAC stereo 44.1 kHz audio present. Eleven sampled frames (0, 0.2, 0.4, 0.6, 0.8, 1.0, 1.2, 1.4, 1.6, 1.8, 1.97 s). Audio content, exact angles, seed, provider revision, and actual UI settings beyond user-stated model/duration are unverified. No source media bundled.

### Original starter prompt proposed in chat
Locked-off tripod framing, no zoom or pan. The woman wearing the gold outfit gently disengages from the group, performs one complete 360-degree standing turn at a brisk, controlled natural pace while laughing softly with a playful, mischievous expression, then returns to her exact original position and pose. Her feet, hips, torso and shoulders rotate naturally together. The four men allow sufficient clearance for her rotation and resume their original positions. Continue the same background music from the preceding clip seamlessly, maintaining its rhythm, tempo, mood and volume, with her natural laughter audible over the music.

Maintain exact character identity, face, face size, facial features, hairstyle, body shape, body size, body proportions, clothing, accessories, poses, and background from the starting frame, with all five people visible. Natural anatomy, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text, and no subtitles.

### User-supplied enhancer output (intended generation prompt; not provider-log verified)
Locked-off tripod framing, no zoom or pan. The woman in the gold outfit steps clear of the men around her, pivots smoothly through one full 360-degree standing turn at a brisk, controlled pace, feet, hips, torso and shoulders rotating together, her hair and the gold fabric swinging with the motion, a playful mischievous expression on her face as she laughs softly through the turn. The four men ease back to give her clearance, watching her, then settle back into their original positions as she completes the rotation and returns to her exact starting pose. The background music carries on seamlessly at the same rhythm, tempo, mood and volume, with her light laughter audible over it, plus soft fabric rustle and footfall on the floor; no other voices, lips closed apart from her laughter.

Maintain exact character identity, face, hairstyle, body shape and proportions, clothing, accessories, poses and background from the starting frame, all five people visible, natural anatomy, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text or subtitles.

### Observed result
Owner reported incomplete 360 rotation. Frame review shows initial release and smile by 0.4 s, side orientation by 0.6 s, back-facing at 1.0 s, opposite side by 1.4 s, front-facing by 1.8 s. Approximate full revolution is supported by this sequence; exact 360 degrees is unmeasured, and feet are not consistently visible. Final arm positions differ from starting pose, surrounding men do not restore initial arrangement, and final composition is wider with partial edge cropping of other people. Camera motion versus changes in scale/composition cannot be conclusively separated from generated frames. Gold outfit details visibly change during turn. Smile and moving hair/fabric visible; audible laugh/music continuity not verified. Result: partial pass for turn, fail for pose restoration and visual continuity. No matched unenhanced control.

### Lessons and next checks (one observation)
- Score turning extent and final pose restoration independently; a front-facing endpoint does not imply the original pose was restored.
- In this run the 2-second turn consumed most of the available clip; time-budget explanation is plausible but not proven. For future neutral motion tests, compare identical prompts at different selected durations, or isolate a turn before testing a return to a starting pose. Alter only one variable per test; do not claim a longer clip guarantees success.
- The enhancer added hair/fabric motion, bystander movement and sound effects, and shortened the appearance lock. Record these text differences, not causal conclusions. No duplicate lock is needed when testing raw enhancer output.
- A still screenshot contains no preceding soundtrack. Exact music continuity is not established by prompt wording alone. Keep audio continuity a separate verification criterion.
- Frame width and character placement changed despite camera lock; garment detail changes also observed. Audit framing, wardrobe, endpoint and visibility separately from motion.

## BW-T03 — Faster continuous rotation, 2026-12-08
Model: BWAI Spicy (owner-established default). Input: preceding BW-T01 final-frame screenshot, IMG_4891.jpeg, same intended reference as BW-T02; provider upload not independently verified. Output 2pOb0v4-XK.mp4, SHA-256 1e704955818425992e1147e469a246f31d8bf169ac5117254fb053f99723a7bb. ffprobe: 2.000 s, 512 × 902, 30 fps, 60 video frames, audio stream present. Reviewed frames 0, 6, 12, 18, 24, 30, 36, 42, 48, 54, 59. Exact audio content, model revision, seed and provider submission logs not verified. No private media bundled.

### Original proposed prompt
Locked-off tripod framing, no zoom or pan. The woman in the gold outfit quickly performs one complete 360-degree standing turn in a fast, continuous, controlled motion, with coordinated rotation of her feet, hips, torso and shoulders. She laughs softly with a playful, mischievous expression throughout the turn and promptly returns to her exact starting position and pose before the clip ends. All four men retain their exact original positions, postures and orientations without stepping back, turning or repositioning. Continue the same background music seamlessly at the original rhythm, tempo, mood and volume, with her playful laughter clearly audible.

Maintain exact character identity, face, face size, facial features, hairstyle, body shape, body size, body proportions, clothing, accessories, poses, and background from the starting frame, with all five people visible. Natural anatomy, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text, and no subtitles.

### User-supplied enhancer output (intended generation prompt)
Locked-off tripod framing with no zoom or pan. The woman in the gold outfit pivots into a fast, continuous 360-degree standing turn, her feet stepping through the rotation as her hips, torso and shoulders follow in a smooth coordinated spiral, her jewelry and the sheer gold skirt swinging out with the spin as her hair lifts and settles. Her expression stays playful and mischievous, lips parted in soft laughter, and she completes the full circle and comes back down into her exact starting position and pose before the clip ends, hands returning to where they rested. All four men hold their exact postures and orientations, their hands staying in contact with her waist and midriff as she spins beneath them, only their eyes tracking her. The same background music continues seamlessly at its original rhythm, tempo, mood and volume, with her playful laughter clearly audible over it.
Maintain exact character identity, face, hairstyle, body shape, clothing, accessories, poses and background from the starting frame, all five people visible, natural anatomy and consistent lighting.

### Observed result
At 0–0.4 s she releases starting pose; at 0.6 s side-facing, 0.8–1.0 s back-facing, 1.2 s opposite side, 1.4 s front-facing. Approximate one full revolution followed by an additional partial turn from 1.6 s through last sampled frame (1.97 s); exact degrees not measurable. Endpoint is sideways rather than original front-facing group pose. Men change head/arm orientations and release contact; they do not hold exact postures. Gold garment details visibly change, composition widens, edge subjects partly cropped. Smile visible; music/laughter content unverified. User reported final pose lost. Partial pass for fast rotation, fail for stopping, endpoint and visual continuity.

### Lessons and next checks
- Faster wording coincided with earlier front-facing orientation than BW-T02, but both the motion and bystander instructions and enhancer rewrite differed; causal speed effect is unproven.
- Continuous movement wording may conflict with a finite action endpoint. For a neutral motion test, distinguish one repetition from a sustained action; test explicit stop and a final stationary hold separately. Do not treat faster motion as evidence of improved accuracy. Record overshoot and final pose as separate metrics.
- Enhancer added ongoing hand contact and gaze tracking and omitted several preservation clauses. The contact requirement conflicts with natural full rotation in this close formation; note that conflicts were observed in the text, not proven causes of specific video defects.
- A single-variable test of endpoint wording or duration would be more informative than changing both. Do not claim a particular duration or wording guarantees compliance.


## BW-T04 — finite turn and final hold, 2026-12-08
Model: BWAI Spicy (owner-established default). Input: intended same starting frame as BW-T03, based on the visible opening frame and conversation; provider upload and seed not independently verified. Source mscfFrpY3M.mp4; SHA-256 `a88a0900b5dbb9396da53eadcdf527fadd47b3cdd576d2dd5cd67a5b04e62af3`. Measured 2.000 s, 512 × 902, 30 fps, 60 frames; audio stream present. Sampled frames 0, 6, 12, 18, 24, 30, 36, 42, 48, 54, 59. Audio content not verified; no source media bundled.

### Original proposed prompt (camera-first revision)
Locked-off tripod framing, no zoom or pan. The woman in the gold outfit performs exactly one fast, smooth 360-degree standing turn and returns to her exact starting-frame position and pose, stops completely and holds that pose until the clip ends. Her feet, hips, torso and shoulders rotate together naturally at a rapid, controlled pace, with a playful, mischievous expression and soft laughter throughout the turn. All four men retain their exact original positions, postures and orientations, allowing only the necessary clearance for her rotation. The same background music continues seamlessly at its original rhythm, tempo, mood and volume, with her playful laughter clearly audible.

Maintain exact character identity, face, face size, facial features, hairstyle, body shape, body size, body proportions, clothing, accessories, poses, and background from the starting frame, with all five people visible. Natural anatomy, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text, and no subtitles.

### User-supplied enhancer output (intended generation prompt)
Locked-off tripod framing with no zoom or pan. The woman in the gold outfit performs one fast, smooth 360-degree standing turn, her feet pivoting, hips, torso and shoulders rotating together at a rapid, controlled pace, her hair and the beaded fabric of her skirt swinging out and settling as she completes the spin and returns to her exact starting position, stopping completely and holding the pose until the end, a playful, mischievous expression on her face with soft laughter throughout. All four men hold their exact original positions, postures and orientations, shifting only the necessary clearance as she rotates around them. The same upbeat background music continues seamlessly at its original rhythm, tempo, mood and volume, with her playful laughter clearly audible, no dialogue.
Maintain exact character identity, face, hairstyle, body shape, body proportions, clothing, accessories, poses and background from the starting frame, all five people visible, natural anatomy, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text or subtitles

### Observed result
Owner reported failure to achieve intended ending. At 0–0.4 s the initial pose begins to release; side-facing at 0.6 s, back-facing at 0.8–1.0 s, opposite side at 1.2 s, near front-facing at 1.4–1.6 s. Front-facing orientation largely holds through 1.97 s without the additional partial turn observed in BW-T03. Exact angular extent cannot be measured from these frames. Arms remain lowered and the initial group pose is not restored. Other people change their arm/head orientations and placements. Gold outfit details and silhouette change. Smile visible. Audio content, precise position, identity and framing fidelity unverified. Partial pass for approximate revolution, pass for stopping further rotation, partial pass for final orientation hold, fail for exact starting pose and visual continuity.

### Lessons and next checks
- Separate rotation extent, stopping, final orientation, and full pose restoration. BW-T04 showed a stationary orientation near the end but not pose restoration. A repeated controlled test is needed before attributing improvement to wording.
- Owner prefers camera-first opening (e.g. locked-off tripod framing, no zoom or pan) when fixed framing is intended, followed by the main action and endpoint; this is a user style preference, not verified provider requirement.
- The 2-second trial leaves a short hold after the turn. A duration-only comparison on a neutral movement task could test whether more time helps endpoint completion. Keep reference and enhancer text identical and avoid asserting success in advance.
- Enhancer retained stop/hold language, added hair/fabric details and upbeat music, and allowed clearance shifts; it condensed preservation wording. Exact music continuity is not established by audio stream presence.
- BW-T01 clarification from owner: three men changed head orientation/attention; white-shirt target was requested, blue- and red-shirt movements were unintended. Red-shirt man was already looking toward the central subject, so the change was head angle, not necessarily a new gaze target. This is a clarification of the existing observation, not a new experiment.

## BW-T05 — three-second revised-enhancer run, 2026-12-08
Model: BWAI Spicy (owner-established default). Source UcYjieiTFm.mp4; SHA-256 `a704860b3300265f6c05049f1de1f69be043f2dcc438f353ec895dd7f7cded91`. Measured 3.000 s, 512 × 902, 30 fps, 90 frames; AAC stereo 44.1 kHz present. Inspected frames 0, 6, 12, 18, 24, 30, 36, 42, 48, 54, 60, 66, 72, 78, 84, 89. Opening composition visually consistent with prior runs; exact input file and provider submission logs unverified. Earlier in the conversation user reported suspected enhancer truncation and already submitted a generation; do not assume that earlier job is this clip or that the full revised text was submitted. No separate clip from that job identified. Audio content not verified. No private media bundled.

### Intended base
Reuse BW-T04 enhanced text verbatim at 3 s. User reported automatic enhancement, first supplied a version matching BW-T04 except terminal punctuation, subsequently reported another rewrite/truncation, then supplied the following revised text with this clip. The actual provider submission text is not independently verified. Not a clean duration-only control.

### User-supplied revised prompt
Locked-off tripod framing with no zoom or pan. The woman in the gold outfit performs one fast, smooth 360-degree standing turn, her feet pivoting, hips, torso and shoulders rotating together at a rapid, controlled pace, her hair and the beaded fabric of her skirt swinging out and settling as she completes the spin and returns to her exact starting position, stopping completely and holding the pose until the end, a playful, mischievous expression on her face with soft laughter throughout. The four men keep their exact original positions, postures and orientations, their hands staying in contact with her waist and midriff as she turns between them, shifting only the necessary clearance as she rotates around them. The same upbeat background music continues seamlessly at its original rhythm, tempo, mood and volume, with her playful laughter clearly audible, no dialogue.
Maintain exact character identity, face, hairstyle, body shape, body proportions, clothing, accessories, poses and background from the starting frame, all five people visible, natural anatomy, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text or subtitles.

### Observations
0–0.4 s holds approximately initial arrangement, facial expression changes. 0.6–1.0 s releases pose and turns sideways; 1.2–1.4 s back-facing; 1.6–1.8 s opposite side; 2.0 s near front-facing; 2.2–2.97 s front-facing, arms down rather than restored. No additional full or partial revolution during final hold; small head/expression/hair movements persist. Men maintain broad standing/kneeling positions but change orientations and hand placements; original contact and group pose not restored. Gold outfit details and silhouette change; framing/composition differs, outer actors partly cropped. Smile visible; audio content unverified. Approximate rotation achieved, stopping achieved, orientation hold largely achieved, full pose restoration failed.

### Lessons
- More time coincided with a longer final orientation hold but not starting-pose restoration. The prompt changed (continuous contact clause added) and actual submission lineage is uncertain, so duration effect is not isolated.
- Distinguish sufficient apparent time after completing a turn from proof of the model's ability to reconstruct an exact initial pose. More duration alone is not demonstrated to solve the issue.
- For future neutral motion tests, audit the submitted prompt after automatic enhancement and log actual settings; do not count a truncated or rewritten prompt as a duration-only control. Separate orientation, limb pose, group arrangement and visual fidelity metrics. Repeated failure does not establish a universal model limit.

## BW-T05 timing clarification (2026-12-08)
Owner noted reduced speed in the 3 s clip. Earlier frame observations for BW-T04 (2 s) and BW-T05 (3 s) place side-facing orientation at approximately 0.6 versus 1.0 s, back-facing at 0.8 versus 1.2 s, and sustained front-facing orientation at 1.6 versus 2.2 s (BW-T05 near-front by 2.0 s). These are sampled visual milestones, not calibrated angular velocities. BW-T05 began the turn later and took longer to reach the final front-facing hold. Hypothesis: the selected duration may affect motion pacing rather than simply add a stationary hold. The changed enhancer wording and uncertain submitted prompt prevent attributing the difference to duration alone. BW-T06 below further demonstrates that a 3 s clip does not invariably produce slower movement.

## BW-T06 — group attention and full-body rotation, 2026-12-08
Model: BWAI Spicy per owner default; selected duration 3 s. New reference BCC23643-D460-4810-A8F8-75A465EB49B3.webp; user supplied the image in chat. The opening composition is visually consistent with that reference, but actual provider upload, seed, revision, and submission logs remain unverified. Output 7xDjhiQcU9.mp4; SHA-256 `c19f5a66c2d3ec6c2efeff77dbfd4b33837409d374cb6cc97b266a61c5dfe728`. ffprobe: 3.000 s, 512 × 908, 30 fps, 90 video frames; audio stream present, 3.000 s. Reviewed frames 0, 6, 12, 18, 24, 30, 36, 42, 48, 54, 60, 66, 72, 78, 84, 89. Audio content not verified; no private media bundled.

### Original proposed prompt (final assistant version)
Locked-off tripod framing with no zoom or pan. The woman in the gold outfit performs one fast, smooth 360-degree standing turn over the 3-second clip, her feet pivoting while her hips, torso and shoulders rotate together in a rapid, controlled motion. Her hair, jewellery and the beaded gold skirt swing naturally with the spin, and she returns to her exact starting position and pose, stops completely, and holds that pose until the clip ends. She keeps a playful, mischievous expression and laughs softly throughout the turn. All four main men keep their attention on her and look at her continuously as she rotates, while retaining their exact original positions, postures and orientations, allowing only the minimum necessary clearance for her turn. The background people also keep their attention on her and look toward her throughout the turn while remaining in their original positions. The same background music continues seamlessly at its original rhythm, tempo, mood and volume, with her playful laughter clearly audible, no dialogue.

Maintain exact character identity, face, face size, facial features, hairstyle, body shape, body size, body proportions, clothing, accessories, poses, and background from the starting frame, with all five main people visible. Natural anatomy, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text, and no subtitles.

### User-supplied enhancer output (intended generation prompt)
Locked-off tripod framing, no zoom or pan. The woman in the gold outfit performs one fast, smooth 360-degree standing turn across the clip, her feet pivoting on the grass while her hips, torso and shoulders rotate together in a rapid, controlled motion; her hair, earrings and the beaded gold skirt swing outward with the spin, catching the dappled garden light. She completes the rotation and settles back into her exact starting position, stops completely and holds the pose, a playful mischievous expression on her face as she laughs softly through the turn. The four men around her keep their eyes fixed on her continuously, heads turning just enough to follow her, their hands and postures staying in place, and the background guests all turn their attention toward her while staying rooted where they stand. Steady upbeat party music continues at its original rhythm, tempo, mood and volume, with her soft laughter clearly audible over it and no dialogue, everyone's lips closed except her laughing mouth.
Maintain exact character identity, faces, hairstyles, body proportions, clothing, accessories and background from the starting frame, all five main people visible, natural anatomy, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text or subtitles.

### Observed result
Opening pose largely held through 0.4 s. Side-facing around 0.6 s, rear-facing at 1.0 s, opposite side at 1.2 s, front-facing at 1.4 s. Turns sideways again at 1.6 s, rear-facing around 1.8–2.0 s, opposite side around 2.2–2.4 s, front-facing at 2.6 s. Approximately two revolutions rather than one; exact angles uncalibrated. At 2.8–2.97 s front-facing orientation held, arms down, original pose not restored. Both initially kneeling men rise; original contacts and close group formation are lost. Foreground men show some head/body orientation toward the subject but continuous gaze is not established; edge subjects become cropped. Several background guests continue facing one another, so collective redirection of attention fails. Garment details and hairstyle change substantially; preserve coverage and wardrobe fidelity in future neutral tests. Composition changes despite fixed-camera wording; physical camera motion versus generated scene changes not established. Smile visible during turn; sound content unverified. Approximate rotation achieved but repetition count failed; stopping and short final orientation hold achieved; pose restoration, group stability, background attention and visual continuity failed.

### Lessons and limitations
- A 3 s clip may contain repeated rather than slower motion: this run showed two approximate revolutions. New reference, actor instructions, enhancer rewrite and other unverified settings prevent a controlled comparison with BW-T05. Neither duration nor the phrase "across the clip" is established as the cause.
- Score repetition count, timing, endpoint orientation, full posture, foreground attention and background attention separately. Distinguish visible head orientation from precise eye gaze and avoid claiming invisible or occluded movements.
- The enhancer described hair/fabric and lighting, specified head tracking, retained stationary hands while asking for movement, and condensed the preservation block. These are textual observations, not causal findings.
- In a neutral movement benchmark, separate individual motion from group reactions and test one variable at a time; repeated failures do not prove a universal limit. Owner's camera-first BWAI style and independent Prompt Builder remain unchanged.


## BW-T07 — isolated hand repositioning, 2026-12-08
Model BWAI Spicy per owner default; intended 2 s. Reference IMG_4891(1).jpeg as supplied in conversation; provider upload and submission logs, seed and exact model revision not independently verified. Video DfcU-z_XxH.mp4, SHA-256 `b0b1a91e8441c08483305e12e17e7fcc05e30a571d0e1c6cb221ef98de109a34`. Measured 2.000 s, 512 × 902, 30 fps, 60 frames; audio stream present, content not verified. Inspected frames 0, 6, 12, 18, 24, 30, 36, 42, 48, 54, 59. No private media bundled.

### Original proposed prompt (final assistant version)
Locked-off tripod framing, no zoom or pan. The kneeling man in the white short-sleeved shirt at lower screen-right lifts his right hand from his raised knee, bends his elbow naturally and places his palm gently on the woman's hip on the screen-right side, nearest the man in the black shirt, at a brisk, controlled pace. His right hand settles into position and remains there until the clip ends. His left hand, head, torso and legs remain unchanged. Everyone else maintains their exact original positions, poses, expressions and hand placements. Soft outdoor ambience, no dialogue.

Maintain exact character identity, face, face size, facial features, hairstyle, body shape, body size, body proportions, clothing, accessories, all unaffected poses and background from the starting frame, with all five people visible. Natural anatomy, realistic hand placement, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text and no subtitles.

### User-supplied enhancer output (intended generation prompt)
Locked-off tripod framing with no zoom or pan. The kneeling man in the white short-sleeved shirt at lower screen-right lifts his right hand from his raised knee, bends his elbow smoothly and places his palm gently on the woman's hip on the screen-right side, nearest the man in the black shirt, at a brisk, controlled pace; his hand settles into position and stays there through the end of the clip while his left hand, head, torso and legs hold their original placement. The woman's chest rises and falls with a slow breath, the gold fabric of her skirt shifting faintly, and the other three men keep their exact poses and hand placements. Soft outdoor ambience with light leaf rustle and distant birds, everyone silent with lips closed, no music. Maintain exact character identity, faces, hairstyles, body shapes, clothing, accessories, unaffected poses and background from the starting frame, all five people visible, natural anatomy and realistic hand placement, consistent lighting.

### Observed result
Owner reported wrong hand. In sampled frames, hand initially resting on raised knee remains on knee; the other hand (already in contact with waist) begins moving up and across around 0.6 s, largely settles by 1.6 s, and remains in changed placement at 1.97 s. Intended hand and intended destination fail. Minor other head and expression changes; all five main people remain visible; fixed composition broadly maintained. Audio content not verified. Anatomical laterality inferred from visible arm continuity; original user destination was explicitly screen-right nearest black-shirt man, not an asserted anatomical right side of the woman. Exact joint angles and finger fidelity not measured. The enhancer added breathing, fabric and ambient sound directions; no causal claim about these changes.

### Lessons and limitations
- Separate actor targeting, moving-limb selection, start landmark, destination landmark, and final hold in review. Both prompts named the intended hand and its starting landmark, but the wrong limb moved in this run. A single failure does not establish that anatomical terminology or reference-based anchoring is inherently ineffective.
- In a future neutral hand-movement benchmark, test one variable at a time: explicitly contrast the moving hand with the stationary hand using their visible starting landmarks, rather than relying on left/right alone. Check laterality against the image and do not treat viewer-right as anatomical right. This is a hypothesis, not a verified remedy.
- Owner requested prompt-only BWAI style throughout the chat, unchanged enhancer review workflow, and automatic evidence logging. Preserve the existing skill and independent builder; no new generation or credits spent here.


## BW-T08 — contrasting stationary and moving hand, 2026-12-08
Model BWAI Spicy per owner default; source 3KUN6dDntW.mp4, SHA-256 `8dff01a3a57c4321c54edd65800048ec3b562d9faf8ade547dd731236f47987b`. ffprobe: 2.000 s, 512 × 898, 30 fps, 60 video frames; audio stream present, content unverified. Examined sampled frames 0, 3, 6, 9, 12, 15, 18, 21, 24, 27, 30, 36, 42, 48, 54, 59. Opening pose differs in hand placement from the previously supplied still; exact reference, submission text, seed, revision, and provider settings beyond model/duration are not independently established. No private media bundled.

### Original proposed prompt (last full assistant version before enhancer)
Locked-off tripod framing, no zoom or pan. The kneeling man in the white short-sleeved shirt at lower screen-right keeps the hand already resting on the woman’s waist completely fixed. He lifts his other hand, the hand resting on his raised knee, bends the elbow naturally and places that palm gently on the woman’s opposite hip, on the side nearest the man in the black shirt, at a brisk, controlled pace. That hand settles into position and remains there until the clip ends. His head, torso and legs remain unchanged. Everyone else maintains their exact original poses and hand placements. Soft outdoor ambience, no dialogue.

Maintain exact character identity, face, face size, facial features, hairstyle, body shape, body size, body proportions, clothing, accessories, unaffected poses and background from the starting frame, with all five people visible. Natural anatomy, realistic hand placement, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text and no subtitles.

The assistant also supplied a shorter motion sentence; exact enhancer input not verified.

### User-supplied enhancer output (intended generation prompt)
Locked-off tripod framing, camera completely static. The kneeling man in the white short-sleeved shirt at lower screen-right keeps the hand on the woman's waist fixed while his other hand lifts smoothly off his raised knee, elbow bending at a brisk, controlled pace, and settles gently onto her opposite hip on the side nearest the man in the black shirt; the palm presses down and stays there for the rest of the clip. His head, torso and legs hold steady, and everyone else keeps their exact poses and hand placements. Soft outdoor ambience with faint breeze and distant birds, everyone silent with lips closed, no dialogue and no music.

Maintain exact character identity, faces, hairstyles, body shapes, clothing, accessories, poses and background from the starting frame, all five people visible, natural anatomy and realistic hand placement, consistent lighting, no morphing, no extra limbs or fingers, no wardrobe changes, no on-screen text or subtitles.

### Observed result
Hand resting on raised knee remains there throughout inspected frames. Other hand initially in contact with torso moves down, notably from approximately 0.4 s onwards and more distinctly by 1.4–1.6 s, to a lower placement by 1.97 s. Red-shirt man's hand also shifts. Minor head/expression changes. All five main subjects remain visible, composition largely stable. Target moving limb, stationary-hand requirement, endpoint and bystander hand lock fail. Audio content unverified. The opening contact configuration is not identical to the earlier still, so no clean controlled comparison with BW-T07.

### Lessons and limitations
- Both an anatomical-side-plus-landmark formulation (BW-T07) and a stationary-hand-first contrasting landmark formulation (BW-T08) failed to select the intended limb in these examples. No proof of a universal failure or internal causal mechanism. Hypothesis: the already extended arm is favored over the stationary arm in this close composition.
- The enhancer's “palm presses down” is an unrequested additional action; cannot establish it caused the result. Do not equate exact words with reliable spatial binding.
- For a future neutral movement benchmark, isolate initial limb lift to a clear, non-contact endpoint before testing a more complex destination. Avoid repeated costly retries of near-identical prompts. Track actual starting frame and submission text separately. Generated storyboard previews are hypothetical, not provider output or validation evidence.

### Additional visual-fidelity audit (owner feedback, 2026-12-08)
Owner reported increased contrast and brightness and reduced natural appearance. Reopened 3KUN6dDntW.mp4 and compared frames 0, 6, 15, 30, 45, 59 with earlier supplied reference IMG_4891(1).jpeg. The exact provider input for this clip is unverified, and framing/contact differences limit direct pixel comparison. Visually, skin is warmer/orange, reds and gold more saturated, shadows deeper. OpenCV grayscale and HSV full-frame descriptive statistics (0–255 scales): reference mean grayscale 132.63, grayscale standard deviation 64.74, 5th percentile 19, mean HSV saturation 134.56; first frame 128.23, 65.72, 12, 169.39; last frame 125.18, 67.00, 11, 175.21. Final mean saturation is approximately 30.2% above the reference, while overall mean grayscale is lower, not higher. These are global descriptive statistics, not calibrated exposure/contrast measurements or evidence of a particular internal model process. Most color change is already apparent at frame zero. Existing consistent-lighting wording did not establish color fidelity. For future neutral motion tests, assess original exposure, white balance, contrast, saturation, natural skin tones and color grading separately; candidate visual lock: “Preserve the original exposure, white balance, contrast, saturation, natural skin tones and color grading; no added color enhancement.” This wording is untested. No change to skill instructions or independent builder; no private media bundled.


---

# SOURCE FILE: BWAI/skills/bwai/references/BWAI-Spicy/OFFICIAL-INTERFACE-GUIDANCE.md

> Original repository path: `BWAI/skills/bwai/references/BWAI-Spicy/OFFICIAL-INTERFACE-GUIDANCE.md` | Source blob SHA: `e3848980b1f4a712dbbc2e4fbe25185c67c281b0`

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


---

# SOURCE FILE: BWAI/skills/bwai/references/EVIDENCE.md

> Original repository path: `BWAI/skills/bwai/references/EVIDENCE.md` | Source blob SHA: `52dba16d7cb3c856702068a2056c6dd59120391f`

# BWAI personal evidence and lessons
Date: 2026-12-08. Unofficial user experiments; not vendor documentation. No personal media bundled. Both source MP4s were re-probed in this session; the prior visual contact sheets were reopened. Prior review notes provide the audio levels; specific sounds were not verified by listening. Exact model revision, seed, costs and full UI settings not recorded. Requested input dimensions are not measured input dimensions.

| Field | BW-01 | BW-02 |
|---|---|---|
| Source filename | wxeNNsisM6.mp4 | yqDx6Z9Rxe.mp4 |
| Video duration | 5.000 s | 2.000 s |
| Dimensions | 670 × 512 | 670 × 512 |
| Frame rate | 30 fps | 30 fps |
| Frames | 150 | 60 |
| Style | Continuous narrative | Structured detailed sections |
| Written duration | Not specified in text; 5 s job | 5 s, despite selected 2 s |
| Audio mean/max (prior review) | -51.8/-28.8 dB | -23.5/-11.5 dB |
| Visual samples | 10, 0–4.5 s at 0.5 s intervals | 10, 0–1.8 s at 0.2 s intervals; prior review also inspected endpoint |

SHA-256 (reverified):
- BW-01: da2cf6f912bb1fc33d7aa5eda1977dc92c5cf0d28ae9946fdf10cd93914922ee
- BW-02: 58f7b6ffd85a22eb405c05d0b86b3d2e515482b72af2f8bc66b33a36977c27e7

## BW-01 source prompt (as provided)
A single continuous eye-level shot with a gentle, smooth zoom-out that widens just enough to hold all four people in a vertical portrait frame. The woman walks in from the left with a natural stride, her hair and the fabric of her outfit shifting softly, and the man in the blue kurta and the gray-haired man in the black shirt ease apart to open a space between them; she steps in close between them, and the two standing men lean inward until their shoulders press against hers. At the same moment the man in the white shirt rises smoothly into a raised, upright half-kneel in front of the black-shirt man, slightly toward her, his head staying above the chest level of the standing group. Her left arm slides behind the blue-kurta man and her left palm settles on his waist from behind while her right palm comes to rest on the kneeling man's shoulder, all four bodies held close with warm, happy expressions, and the group settles and holds the pose through the final beat. Soft indoor room tone with faint fabric rustle and quiet footsteps, warm natural breathing; everyone stays silent with lips closed and no music.

Maintain exact facial identity, hairstyle, body build, clothing and relative heights from the starting frame for all four people, natural anatomy and hands, seamless unified background, clean visuals with no on-screen text.

Observed: 0–1 s woman turns and begins approach; 1–2 s approaches, white shirt lowers; 2–3 s group forms, kneeling and reaching; 3–4 s arm adjustments and inward lean; 4–4.5 s sampled close portrait hold. Composite division disappears as scene merges. White-shirt man lowers from standing, not rises. Output landscape. Hidden hand contact and precise height, identity fidelity and individual sound effects not verified. Indoor room tone mismatched the garden setting in the instruction, not necessarily rendered audio.

## BW-02 source prompt (as provided)
Create an ultra-realistic, high-definition, 5-second continuous video using the uploaded composite reference image with dimensions of 1900 × 1448 pixels.

REFERENCE IDENTIFICATION

* Left section: The woman joining the group.
* Right section: Three men wearing a blue kurta, black shirt and white shirt.
* Treat all four individuals as separate, permanently locked character identities.

SCENE AND BACKGROUND

Use the woman’s original background from the left section as the common background for the entire scene. Seamlessly integrate all four people into this environment. Remove the original division between the two photographs.

Maintain consistent lighting, natural shadows, perspective and photographic realism throughout the video.

CHARACTER MOVEMENT AND POSITIONING

The woman naturally walks toward the three men. The blue-kurta man and the gray-haired man wearing the black shirt slightly move apart, creating just enough space for her to stand very closely between them.

Simultaneously, the white-shirt man moves slightly forward and assumes a raised, upright half-kneeling position in front of the black-shirt man, positioned slightly toward the woman.

Even after kneeling, his forehead should remain above the chest level of the standing individuals, using a naturally raised kneeling posture without stretching or altering his body proportions.

The woman naturally reaches her left arm behind the blue-kurta man and rests her left palm on his waist from behind. She gently places her right palm on the kneeling man’s shoulder.

The two standing men gently lean inward toward her, maintaining close shoulder-to-shoulder contact.

FINAL PHOTOSHOOT POSE

* Blue-kurta man standing on the left.
* Woman standing immediately beside him.
* Gray-haired man wearing the black shirt standing immediately to her right.
* White-shirt man in a raised kneeling position in front of the black-shirt man and slightly toward the woman.

All four people must remain very close together. The final pose should express the warmth, happiness and affection of a family reunion after a long separation.

Create the emotional feeling of a group hug without requiring everyone to physically embrace. Maintain comfortable body contact, natural expressions and realistic hand placement.

Keep the woman’s outfit clearly visible from the front.

STRICT APPEARANCE PRESERVATION — HIGHEST PRIORITY

* Preserve the exact original facial identity of every person throughout every frame.
* Preserve facial features, facial structure, hairstyle, skin tone and age appearance.
* Preserve original body shape, body size, build and natural physical proportions.
* Preserve everyone’s original clothing exactly, including design, color, material, embroidery, fit, coverage and accessories.
* No clothing additions, removals or alterations.
* All three men have an intended standing height of 177 cm.
* The woman’s height must not exceed 174 cm.
* Maintain accurate relative height differences.
* Do not slim, enlarge, broaden, shorten, stretch or reshape anyone.
* Do not sacrifice identity or body consistency to accommodate the composition.

ACTION TIMELINE

0–1.5 seconds: The woman approaches the group naturally while the two standing men create space.

1.5–3.5 seconds: She takes her position between the two men. The white-shirt man smoothly assumes his raised kneeling position. The woman naturally positions her hands on the blue-kurta man’s waist and the kneeling man’s shoulder.

3.5–5 seconds: All four people settle into the final close, affectionate reunion pose and hold it naturally for the photoshoot.

CAMERA AND CINEMATOGRAPHY

Use a single continuous shot with a gentle, smooth zoom-out to accommodate all four people.

Maintain a close group portrait composition. Avoid excessive zoom-out or unnecessary empty space around the group.

Use an eye-level camera perspective, realistic depth of field, smooth natural movement, sharp facial details, realistic hand placement and professional photographic lighting.

MANDATORY OUTPUT FORMAT

* Input reference: 1900 × 1448 pixels.
* Output aspect ratio: 9:16 vertical mobile-screen format.
* Target output resolution: 1080 × 1920 pixels, Full HD.
* Duration: 5 seconds.
* Naturally extend the background vertically to accommodate the mobile-screen composition.
* Keep all four people comfortably within the frame.
* Do not stretch, compress, resize or distort individuals to fit the vertical format.

NEGATIVE CONSTRAINTS

No face changes, identity swapping, facial morphing, body resizing, body slimming, wardrobe changes, additional clothing, missing accessories, incorrect height differences, excessively low kneeling, unnatural stretching, unrealistic hand placement, floating hands, extra fingers, extra limbs, duplicated people, additional people, flickering, sudden movements, camera shaking, split screens, collage borders, background switching or excessive zoom-out.

Observed: 0–0.4 s turns; 0.4–0.8 s approaches and white shirt steps forward; 0.8–1.2 s lowers toward kneel and woman reaches; 1.2–1.6 s group adjusts arms and moves closer; 1.6–1.8 s woman turns head toward camera and group forms. Previous endpoint review notes residual seam, angled torso and hidden hand placement unverified. At 1.8 s a vertical background discontinuity remains visible. Actual output is 2 s and landscape; exact relative heights and facial fidelity not verified. No isolated speed-term test.

## Lessons
| ID | Evidence and count | Corrective instruction and check |
|---|---|---|
| BW-L01 | Two runs show overlapping turns, steps, kneeling and arm adjustment | Assign each actor a specific action, use concurrent connectors; inspect each endpoint. Arbitrary four-person choreography is not guaranteed. |
| BW-L02 | One run: 5 s written timeline compressed to 2 s | Match written duration to selected setting; verify actual duration and final hold. Mechanism not proven universal. |
| BW-L03 | Both runs landscape despite portrait wording | Set format in UI if supported; check actual dimensions, never promise 1080p from prose alone. |
| BW-L04 | First prompt says rises, standing person lowers; second also lowers | Match verb to visible start posture; use lowers into an upright half-kneel for standing start. |
| BW-L05 | First seam disappears; second residual seam visible | Specify common background, consider unified input, inspect transition and endpoint. Cause not isolated. |
| BW-L06 | Style and duration changed together | Do not rank prompt styles or Spicy vs Spicy 2; controlled one-variable tests needed. |
| BW-L07 | Owner preference established in prior chat | One continuous English prompt; actor anchors, anatomical motion, brisk controlled pace, scene locks and no additional actions. Not an experimentally isolated optimization. |

## New lesson format
ID/date, model/revision if known, prompt and settings, source identifier, actual output metadata, observed result and count, confirmed/suspected cause, smallest remedy, preventive check, and remaining uncertainty. Keep media private unless explicitly authorized.


---

# SOURCE FILE: BWAI/skills/bwai/references/PROMPT-ENHANCE-GUIDANCE.md

> Original repository path: `BWAI/skills/bwai/references/PROMPT-ENHANCE-GUIDANCE.md` | Source blob SHA: `1143f938a22e37531dede9784af7eb11276b45fd`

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


---

# SOURCE FILE: BWAI/skills/bwai/references/TECHNICAL-ARCHIVE-2026-12-10.md

> Original repository path: `BWAI/skills/bwai/references/TECHNICAL-ARCHIVE-2026-12-10.md` | Source blob SHA: `34c675dca55fec45adc8b62015e0b07177da46ef`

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


---

# SOURCE FILE: BWAI/.codex-plugin/plugin.json

> Original repository path: `BWAI/.codex-plugin/plugin.json` | Source blob SHA: `adbec78f58e0df98bced89fc8c3c68a0a961c818`

{
  "interface": {
    "displayName": "BWAI",
    "shortDescription": "BWAI motion prompts",
    "longDescription": "Write concise, natural-language image-to-video motion prompts with precise actor identification, anatomy, timing, continuity locks and lessons from real user tests.",
    "developerName": "Krish",
    "defaultPrompt": "Write a BWAI motion prompt for my reference image and requested action.",
    "category": "Other",
    "capabilities": []
  },
  "name": "bwai",
  "version": "1.4.3",
  "description": "Independent personal BWAI Spicy and Spicy 2 motion-prompt writing and evidence review skill. Prompt-only; no external tools or generation dependencies.",
  "author": {
    "name": "Krish",
    "email": "eminem252life@gmail.com"
  },
  "keywords": [],
  "skills": "./skills"
}


---

# SOURCE FILE: README.md

> Original repository path: `README.md` | Source blob SHA: `6165c9cc45739f24d2e4348026dd4415b8c50682`

# Motion and Sound Prompt Generator

Independent, private repository for authorized, non-sexual AI motion and sound prompt research. This repository is separate from the AI-Video-Production-Toolkit and other projects.

## BWAI package — current release 1.4.3

The BWAI folder contains two distinct skill methods under one package, with a unified default workflow:

- **[BWAI Motion Prompt Director](BWAI/skills/bwai/SKILL.md):** the original evidence-led motion director, including model-specific interface guidance and separate Spicy / Spicy 2 experiment records.
- **[BWAI Prompt Builder](BWAI/skills/bwai-prompt-builder/SKILL.md):** the source-based anatomical and animation-beat method, used as the default package router.
- **[Prompt Enhance support clarification](BWAI/skills/bwai/references/PROMPT-ENHANCE-GUIDANCE.md):** BWAI support's 2026-12-25 explanation for Spicy and Spicy 2, including inputs, motion-writing guidance, approximation limits and pre-generation checks.

### Default prompt workflow

Owner decision (2026-12-15): when the BWAI package is selected or @bwai is invoked for prompt writing, read both methods and combine their complementary knowledge internally to produce **one copy-ready English motion prompt**. Director-only, Builder-only, or independent A/B comparisons are available when explicitly requested. Keep empirical experiment logs and source-derived notes distinct.

For Prompt Enhance on either Spicy or Spicy 2, consult the support clarification. It records that Enhance uses model-specific instructions and works from the current starting image, prompt and selected clip length; support says it does not search a separate knowledge base. The practical writing rules are to label each person distinctly from the image, name the moving body part, describe one clear movement per beat, use **while** for simultaneous actions and **then** for sequence, and clarify actor-relative left/right versus screen direction. Timing, joint angles and repetition counts are approximate. Compare the original and enhanced text before generation, checking actors, body parts, directions, beat order, counts, timing, stationary constraints, camera changes and invented actions. For short clips, remove optional movements and keep the camera fixed when no camera move is wanted.

This is support-reported guidance, not a generation test, provider implementation disclosure, or proof that Spicy and Spicy 2 behave identically. Preserve the separate model-specific evidence logs; do not count the support reply as a test or make causal performance claims from it.

## Historical and technical references

- [Historical BWAI playbook](BWAI/SKILL.md) — preserved v0.1.3 playbook, source commit `0fcfd7093a87ae489f5c0f00974c8a58fba4629b`, blob `72f8e544fb8620d1b9ecc91ca88c54b679dc5541`.
- [Technical findings](BWAI/BWAI_TECHNICAL_FINDINGS.md) — dated archival summary of 13 video audits.
- [Sanitized evidence inventory](BWAI/BWAI_RESTRICTED_EXPERIMENTS.md) — aggregate numerical records and verification boundaries, not a generation guide.
- [Director evidence](BWAI/skills/bwai/references/EVIDENCE.md), [Spicy experiment log](BWAI/skills/bwai/references/BWAI-Spicy/EXPERIMENTS.md), and [Spicy 2 experiment log](BWAI/skills/bwai/references/BWAI-Spicy-2/EXPERIMENTS.md) — retain model-specific provenance.
- [Historical v1.3.0 master prompt](BWAI/BWAI_MASTER_PROMPT.md) and root-level historical playbook remain archival; use the active skill files for current instructions.
- [December 10 technical archive](BWAI/skills/bwai/references/TECHNICAL-ARCHIVE-2026-12-10.md) — unclassified aggregate measurements and limitations.

## Repository boundary

Keep this project independent. Do not merge it into or modify another project when maintaining this repository. Preserve historical sources and distinguish verified measurements, support-reported guidance, reported settings and hypotheses. No private media, explicit source prompts, credentials or paid generation calls are included. Keep evidence with unidentified models unclassified.

The ChatGPT plugin and GitHub are separate release surfaces; verify both after future updates. See the [BWAI package README](BWAI/README.md), [plugin package manifest](BWAI/plugin.json), [Codex plugin manifest](BWAI/.codex-plugin/plugin.json), and [synchronization record](BWAI/SYNC-STATUS.md).

## Published private ChatGPT plugin

[Open the BWAI plugin](https://chatgpt.com/plugins/plugins_6b17ae709c708191b0e761eca11013c3)


---

## Consolidation coverage note

This document includes the repository's root README and every file present in the `BWAI/` subtree at the time of consolidation, including plugin metadata, package/skill instructions, research records, technical archives, experiment logs, Discord findings, and supporting references. The original files remain unchanged. For the complete source-path inventory, inspect the headings above beginning with `SOURCE FILE:`; each section records the original path and source blob SHA.
