# Analysis Rubric

Use this rubric to evaluate paper quality consistently.

## Scoring Scale

- `2`: strong
- `1`: partial or unclear
- `0`: weak or missing

## 1) Problem Framing and Motivation

- State a clear research question.
- Explain practical or scientific importance.
- Define scope and assumptions.

## 2) Novelty and Positioning

- Compare with the most relevant prior work.
- Clarify what is new (method, theory, data, benchmark, or application).
- Avoid novelty claims without direct comparison.

## 3) Methodological Soundness

- Specify model/system assumptions.
- Provide complete algorithmic or mathematical definitions.
- Justify design choices instead of only reporting outcomes.

## 4) Experimental Rigor

- Use strong and fair baselines.
- Use proper train/validation/test separation.
- Include ablations for key components.
- Report failure cases and sensitivity where relevant.

## 5) Statistical Credibility

- Report variance (std, CI, or multiple runs).
- Use significance testing when comparisons are close.
- Flag small sample size, noisy metrics, or unstable training.

## 6) Reproducibility and Transparency

- Specify datasets, preprocessing, and splits.
- Specify hyperparameters and compute budget.
- Provide code, checkpoints, or pseudocode sufficient for reproduction.

## 7) Limitations, Risk, and Ethics

- Acknowledge boundary conditions and likely failure modes.
- Discuss safety, fairness, privacy, or misuse concerns if applicable.
- Avoid overclaiming generalization beyond tested settings.

## 8) Practical Impact

- Estimate expected gains versus complexity cost.
- Identify deployment blockers (latency, memory, data access, legal concerns).
- Recommend follow-up experiments before adoption.

## Red Flags

- Missing baseline against strongest prior method.
- No ablation despite multi-component method.
- Selective metric reporting without negative results.
- Ambiguous data split or leakage risk.
- Conclusions that exceed the evidence.

## Scoring Record Requirements

For each criterion, record:
- `score`: 0/1/2
- `evidence`: one sentence anchored to section/table/figure
- `risk`: one sentence on why this may matter
