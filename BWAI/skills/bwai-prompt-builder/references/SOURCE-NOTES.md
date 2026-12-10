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
