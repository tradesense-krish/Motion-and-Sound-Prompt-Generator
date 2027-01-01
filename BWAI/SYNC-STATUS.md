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

## 2026-12-31 — evidence batch, BW-T11 to BW-T22

Twelve supplementary Spicy records from owner-supplied frames and contact sheets, committed as one consolidated file at `BWAI/skills/bwai/references/BWAI-Spicy/BW-T11-T22-2026-12-31.md`.

- All twelve records are metadata-unverified. No `ffprobe` output was supplied for any clip; dimensions, duration and sampling intervals are as stated in each record and were not independently re-measured.
- Two evidence pairs remain open: BW-T13 has no base prompt, BW-T14 and BW-T15 have no enhanced text.
- Director 1.3.1 → 1.3.2 adds displacement assignment, switch spacing, beat budgeting, cast counting, off-action actor persistence and camera-axis rules to section 2.
- Builder untouched at 1.1.3. Spicy 2 log unchanged. December 10 archive, restricted inventory and root playbook preserved.
- Both manifests raised to 1.4.4.
- No video generation, paid model call, media upload, or credit spend was performed.
