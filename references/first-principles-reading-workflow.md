# First-Principles Reading Workflow

Use this as the default deep-reading workflow.

## Mode

- Think from first principles and common sense.
- Omit pleasantries.
- Ground every key statement in recognized paper content.

## Required 6-Point Structure

1. **Task**

- State what problem the paper solves.
- Formalize as much as possible (objective, constraints, variables, setting, assumptions).

2. **Challenge**

- Explain where traditional methods fail or are insufficient.
- Distinguish optimization difficulty, modeling mismatch, data limitations, and system constraints.

3. **Insight & Novelty**

- Explain what inspired each insight.
- State each insight precisely (what changed in understanding), including what inspired this insight.
- Identify novelty type: architecture, methodology, strategy, objective, data, or evaluation protocol.
- For each novelty, use this strict format:
  - `[Problem solved by the innovation] -> [Insight that inspired it] -> [Innovation designed (specific)]`

4. **Motivation**

- Reconstruct the idea-generation chain of this paper as questions.
- If applicable, prefer concise "Previous methods did X, so can we try Y?" style.
- Show how the ideas and methods are proposed in this paper, giving the shortest first-principles path from problem essence to the proposed method.

5. **Method Design**

- Provide a step-by-step pipeline summary: input -> processing -> output.
- Explain the specific operations and technical details of each processing stage.
- If a model architecture is involved, explain each module's role and how modules collaborate.
- If formulas or algorithms are present, explain their meaning and function in plain language.

6. **Experimental Performance and Advantages**

- Explain how effectiveness is validated and the purpose of each experimental component.
- Describe experimental design/setup clearly (datasets, baselines, protocol, metrics, and settings as available).
- Identify which metrics surpass baselines and report representative key data points and conclusions.
- Explain under which datasets/scenarios the advantages are most pronounced, with concrete evidence.
- Identify limitations acknowledged or implied by the paper (for example: generalization, computational overhead, or data dependence).

7. **Research inspiration**

- Provide concrete ideas the user can reuse:
  - two transferable hypotheses
  - two follow-up experiments
  - one high-risk/high-reward direction
- Mark likely risks when adapting each idea.

8. **Potential flaw**

- Analyze limits of the current scenario and extension paths (more dimensions, conditions, constraints).
- Analyze data-pathology risks (noise, shift, sparsity, confounding, long-tail, missingness, non-stationarity).
- Select one high-value difficulty worth deeper paper-level investigation and justify why.

### Method Design (Primary Focus; extremely detailed)

### Experimental Performance and Advantages

## Evidence Rule

- For every major claim above, provide at least one anchor (section/page/figure/table).
- If evidence is partial, mark it explicitly.
