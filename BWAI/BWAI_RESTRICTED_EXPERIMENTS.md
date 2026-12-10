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
