---
name: bwai-prompt-builder
description: Use when BWAI is selected for a motion-prompt task, or when a separate source-based BetterWaifu prompt-builder response, anatomical action breakdown, pose vocabulary, or independent prompt comparison is requested.
---
# BWAI Prompt Builder — independent source-based method
Version 1.0.0 | 2026-12-08 | Unofficial, independently authored reference adaptation.

## Scope and dispatch
This is the second method in the BWAI package, not a revision of the original Motion Prompt Director. It requires no external tools or network access to write prompts. Read [SOURCE-NOTES.md](references/SOURCE-NOTES.md) for the source-derived field model and evidence limitations. Work only from the user's current reference and requested motion. Use authorized references and appropriate non-sexual, consensual actions. Never submit generation, spend credits, upload media or claim vendor validation.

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
