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
