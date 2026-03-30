# Paper Type Routing

Use this guide to route papers to the correct workflow.

## Type Labels

- `survey`: review/synthesis oriented paper
- `non-survey`: original method/theory/system/benchmark paper
- `hybrid/uncertain`: mixed signals or incomplete recognized content

## Classification Signals

## Signals favoring `survey`

- Title contains terms like `survey`, `review`, `overview`, `taxonomy`, `systematic review`.
- Abstract emphasizes synthesis/comparison of many prior works.
- Sections focus on taxonomy, trends, challenges, open problems.
- Few or no original experiments beyond illustrative summaries.

## Signals favoring `non-survey`

- Abstract claims a new method/model/theorem/system.
- Sections include method details, experiments, and ablations.
- Quantitative benchmark gains are central to contribution.
- Includes implementation/training details for a new approach.

## Routing Procedure

1. Collect at least three independent signals from recognized content.
2. Assign type and confidence:
   - `high`: 3+ strong aligned signals
   - `medium`: 2 aligned signals with minor contradictions
   - `low`: sparse or conflicting signals
3. If confidence is `low`, mark `hybrid/uncertain` and run both core checklists.

## Survey Workflow Requirements

Route survey papers to [survey-reading-workflow.md](survey-reading-workflow.md) and cover:
- scope of covered fields/tasks
- background and motivation
- methods and research classification
- comparison and summary
- trends and future directions
- learning and application
- knowledge distillation

## Non-Survey Workflow Requirements

- Check novelty claim against related work scope.
- Check method definition completeness.
- Apply detailed `Method Design` analysis:
  - input -> processing -> output pipeline with technical details for each stage
  - module-level role/collaboration analysis when architecture is present
  - plain-language interpretation of formulas/algorithms and their role
- Check baseline fairness and ablation sufficiency.
- Check statistical reporting and stability.
- Apply `Experimental Performance and Advantages` analysis:
  - effectiveness validation logic and purpose of each experiment
  - representative metric improvements against baselines
  - strongest-performance scenarios/datasets with concrete evidence
  - explicit limitations (generalization, compute overhead, data dependence, etc.)
- Check reproducibility details (data, code, hyperparameters).

## Routing Record Requirements

Record the following:
- Routed type (`survey`, `non-survey`, or `hybrid/uncertain`)
- Confidence (`high`, `medium`, `low`)
- At least three evidence anchors supporting the decision
