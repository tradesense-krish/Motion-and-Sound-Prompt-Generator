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
