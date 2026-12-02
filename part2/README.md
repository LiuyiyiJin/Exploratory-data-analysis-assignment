# Part 2 — Agentic Data Analysis

## Tool choice

This submission uses a reproducible local EDA agent implemented in Python. It is an agentic orchestration layer over pandas, seaborn and scikit-learn: the agent observes the dataset, selects analysis tools based on schema and target availability, executes those tools, records its trace, generates candidate insights, and sends them to an independent validator.

The workflow was chosen because it can run in Colab without an API key. An optional PandasAI/LLM handoff is included in the notebook, but any external agent output must still pass the independent validation step.

## Deliverable

- [`agentic_eda_titanic.ipynb`](agentic_eda_titanic.ipynb)

The notebook includes:

1. Agent objective and safety rules.
2. A tool library for profiling, numeric summaries, missingness, outlier scans, target-rate comparisons and charts.
3. An observe → plan → act → generate loop with a visible execution trace.
4. Candidate insight generation from structured evidence.
5. Independent recomputation and validation of each claim.
6. Agent-selected clustering and anomaly detection.
7. A reflection on what the agent automated and where human judgment remains necessary.

## Difference from Part 1

Part 1 follows a planned end-to-end data-science workflow. Part 2 focuses on how an AI agent chooses and sequences exploratory tools, records its actions, and validates its own proposed insights.
