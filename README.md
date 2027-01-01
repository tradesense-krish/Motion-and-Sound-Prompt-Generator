# Motion and Sound Prompt Generator

Independent, private repository for authorized, non-sexual AI motion and sound prompt research. This repository is separate from the AI-Video-Production-Toolkit and other projects.

## BWAI package — current release 1.4.4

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
- [Spicy supplementary records BW-T11 to BW-T22](BWAI/skills/bwai/references/BWAI-Spicy/BW-T11-T22-2026-12-31.md) — twelve metadata-unverified records, 2026-12-31.
- [Historical v1.3.0 master prompt](BWAI/BWAI_MASTER_PROMPT.md) and root-level historical playbook remain archival; use the active skill files for current instructions.
- [December 10 technical archive](BWAI/skills/bwai/references/TECHNICAL-ARCHIVE-2026-12-10.md) — unclassified aggregate measurements and limitations.

## Repository boundary

Keep this project independent. Do not merge it into or modify another project when maintaining this repository. Preserve historical sources and distinguish verified measurements, support-reported guidance, reported settings and hypotheses. No private media, explicit source prompts, credentials or paid generation calls are included. Keep evidence with unidentified models unclassified.

The ChatGPT plugin and GitHub are separate release surfaces; verify both after future updates. See the [BWAI package README](BWAI/README.md), [plugin package manifest](BWAI/plugin.json), [Codex plugin manifest](BWAI/.codex-plugin/plugin.json), and [synchronization record](BWAI/SYNC-STATUS.md).

## Published private ChatGPT plugin

[Open the BWAI plugin](https://chatgpt.com/plugins/plugins_6b17ae709c708191b0e761eca11013c3)
