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
