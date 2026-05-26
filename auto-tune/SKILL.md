---
name: auto-tune
description: Design and guide hyperparameter tuning workflows for machine learning experiments, including standard parameter search for established training pipelines and custom parameter exploration for novel research methods. Use when Codex needs to plan search spaces, choose tuning strategies, add Optuna-style experiment loops, structure experiment logging, analyze ablations, or summarize tuning results.
---

# Auto-Tune

Ask the user which mode they need before giving recommendations.

## Mode Selection

Ask:

> Which mode do you want to use?
> - **General**: Standard ML hyperparameters for a fixed training pipeline
> - **Special**: Custom hyperparameters for a novel research project

## General Mode

Use this mode when the user already has a working pipeline and wants to optimize common hyperparameters.

### Information Gathering

Ask one question at a time:

1. What framework are you using, and what task is it solving?
2. What model architecture are you using?
3. What hyperparameters are you currently using?
4. What compute budget do you have?
5. What metric are you optimizing?

### Search Space

Define a search space based on the task and model. Common defaults:

| Parameter | Range | Scale | Notes |
|-----------|-------|-------|-------|
| Learning rate | 1e-5 to 1e-2 | Log-uniform | Usually the most impactful parameter |
| Batch size | {8, 16, 32, 64} | Categorical | Trade off stability and memory |
| Weight decay | 1e-6 to 1e-3 | Log-uniform | Regularization strength |
| Dropout | 0.0 to 0.5 | Uniform | More useful on smaller datasets |
| Warmup steps | 0 to 10% of total | Linear | Improves stability |
| Epochs | 10 to 100 | Integer | Prefer early stopping |
| LR scheduler | cosine, linear, constant | Categorical | Cosine is often a good default |

Adjust based on model type:

- **Transformer-based**: Focus on learning rate, warmup, weight decay, and batch size
- **CNN-based**: Consider momentum, Nesterov, and augmentation parameters
- **Small dataset (<1k)**: Emphasize dropout, weight decay, and augmentation

### Strategy

Recommend an optimization strategy based on budget:

- **<10 runs**: Random search over wide ranges
- **10-50 runs**: Bayesian optimization with Optuna
- **50+ runs**: Bayesian optimization with pruning
- **Very tight budget**: Successive halving or ASHA

### Code Generation

Generate or modify training code to support structured hyperparameter search. Example:

```python
import optuna

def objective(trial):
    lr = trial.suggest_float("lr", 1e-5, 1e-2, log=True)
    batch_size = trial.suggest_categorical("batch_size", [16, 32, 64])
    weight_decay = trial.suggest_float("weight_decay", 1e-6, 1e-3, log=True)
    dropout = trial.suggest_float("dropout", 0.0, 0.5)

    # training loop
    return best_metric
```

### Result Reporting

Report results in this format:

```text
## Best Configuration
- Metric: [value] ([metric name])
- Parameters: [key-value pairs]

## Top 5 Configurations
| Rank | Metric | LR | Batch | Weight Decay | Dropout |
|------|--------|----|-------|--------------|---------|

## Parameter Importance
[most influential parameters]

## Insights
[interactions, sensitivities, and practical interpretation]

## Recommended Next Steps
- Refine around the best region?
- Ensemble top configurations?
- Add or remove parameters?
```

## Special Mode

Use this mode when the project introduces custom hyperparameters or novel method components.

### Information Gathering

Ask these questions one by one and adapt follow-ups to the answers:

1. What is the project about, and what novel component are you introducing?
2. What new hyperparameters does the method introduce?
3. For each custom parameter:
   - What is its name?
   - What does it control?
   - What values are valid?
   - How sensitive is the model to it?
4. What metrics define success, and what baselines matter?
5. Are there constraints such as runtime, memory, or fairness?
6. Which parameters are novel versus standard?
7. Are there dependencies between parameters?
8. What values were previously reported as best?
9. How many seeds or repeated runs are required for significance?

### Search Space

Define custom search spaces collaboratively:

```text
## Detected Custom Parameters

| Parameter | Type | Range | Sensitivity | Notes |
|-----------|------|-------|-------------|-------|
| [param1]  | float | [0.1, 10.0] | High | Controls [meaning] |
| [param2]  | int | {1, 2, 4, 8} | Medium | Number of [things] |
| [param3]  | categorical | {typeA, typeB} | Low | Architecture choice |

## Standard Parameters Included
[standard parameters also tuned]
```

### Strategy

For research-oriented tuning:

1. Validate replication with the reported values.
2. Tune custom parameters individually before joint optimization.
3. Run joint optimization after understanding single-parameter effects.
4. Perform sensitivity analysis near the best region.

### Result Reporting

Report results with research framing:

```text
## Best Configuration Found
- Primary Metric: [value] ([metric name])
- Secondary Metrics: [list]
- Baseline Comparison: [improvement over baseline]

## Custom Parameter Analysis
| Parameter | Best Value | Impact | Interpretation |
|-----------|------------|--------|----------------|

## Novel Parameter Insights
[what the best values imply about the method]

## Statistical Significance
- Mean +- Std over [N] runs
- p-value vs baseline: [value]

## Paper-Ready Summary
[2-3 sentence summary for an experiment section]

## Recommended Next Steps
- Which parameters should be fixed for the final method?
- What additional experiments are still needed?
- Which parameters are not worth carrying forward?
```

## Universal Principles

Apply these in both modes:

1. Understand the problem before proposing tuning.
2. Log every run with config, seed, and metrics.
3. Respect the user's compute budget.
4. Prefer structured outputs such as JSON or CSV.
5. Surface plots or parameter importance when possible.
6. Fail fast by identifying bad runs early.
