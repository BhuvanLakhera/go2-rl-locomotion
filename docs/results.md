<a id="historical-results-with-the-original-denominators"></a>

# Obstacle-learning results

The following table summarizes nominal simulated traversal results from the
technical report (v1.1.0, §4.1). The README chart uses these same counts;
[benchmark-counts.csv](benchmark-counts.csv) contains the plotted data.

| Nominal fixture | Fixed-Mixture Policy | Adaptive-Frontier Policy | Pretrained Reference |
|---|---:|---:|---:|
| Isolated 16 cm | 30/32 | 22/32 | 1/32 |
| Isolated 18 cm | 31/32 | 12/32 | 0/32 |
| Three-riser 16 cm | 31/32 | 12/32 | 0/32 |
| Three-riser 18 cm | 25/32 | 1/32 | 0/32 |
| **Combined 16–18 cm** | **117/128** | **47/128** | **1/128** |

Fixed-Mixture Policy: 91.40625%; Adaptive-Frontier Policy: 36.71875%;
Pretrained Reference: 0.78125%.
Fixed sampling completed 54.6875 percentage points more trials than the adaptive
sampler in this comparison.

- Two evaluation seeds, 173 and 271; 16 assigned first episodes per fixture per
  seed. Each fixture totals 32 episodes; the four frontier fixtures total 128.
- Completion is scored by the supported-traversal detector, which distinguishes
  a full climb from a partial foothold. Independent contact measurements were
  not available.
- One trained policy per condition. The historical pretrained reference is a
  different-budget reference, not a matched extra-training control.
- The table uses the simulation geometry, termination rules and evaluation
  protocol specified in the technical report.
- The 28 cm staircase video is a demonstration without a measured success rate
  or per-riser contact validation.

Source: [public technical report](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/blob/main/TECHNICAL_REPORT.md),
[versioned report](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/releases/tag/v1.1.0).
[Source and media provenance](media-provenance.json).
