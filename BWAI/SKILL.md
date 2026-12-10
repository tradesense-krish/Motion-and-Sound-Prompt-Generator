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
