# auto-tune

A Codex skill for AI-assisted hyperparameter tuning. It supports two workflows:

- **General Mode**: tune standard hyperparameters for an existing training pipeline
- **Special Mode**: define and tune custom research-specific hyperparameters for novel methods

## Repository Layout

```text
auto-tune/
├── README.md
├── LICENSE
└── auto-tune/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

The installable Codex skill is the [`auto-tune/`](./auto-tune) directory.

## Install In Codex

### Option 1: Manual install

Copy the `auto-tune/` directory into your local Codex skills folder:

- Windows: `%USERPROFILE%\\.codex\\skills\\auto-tune\\`
- macOS/Linux: `~/.codex/skills/auto-tune/`

Then restart Codex.

### Option 2: Install from GitHub

Install the `auto-tune/` path from this repository with your Codex skill installer workflow, then restart Codex.

## Usage

Invoke the skill explicitly as `$auto-tune`, or let Codex pick it when you ask for hyperparameter tuning help.

Example prompts:

```text
Use $auto-tune to design an Optuna search space for my PyTorch classifier.
```

```text
Use $auto-tune to plan ablations for a custom loss coefficient in my research model.
```

## What The Skill Does

1. Asks whether the task is a standard pipeline problem or a novel research problem
2. Collects the minimum context needed: framework, model, metric, budget, and constraints
3. Proposes a search space and search strategy matched to the budget
4. Helps generate or modify training code for structured tuning
5. Summarizes results, sensitivities, and next-step experiments

## License

MIT. See [LICENSE](./LICENSE).
