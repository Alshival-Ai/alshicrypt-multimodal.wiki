# Research Paper Review - 2026-03-23

Scope reviewed:
- `paper/main.tex`
- `paper/generated/metrics.tex`
- `paper/generated/metrics.json`
- `paper/scripts/generate_assets.py`
- `pokemon_distort.py`
- `train_pokemon_model.py`
- `training/models.py`

## Findings

1. The manuscript materially overstates how stochastic the released paired dataset is.
- Paper locations: `paper/main.tex:24-26`, `paper/main.tex:72-89`, `paper/main.tex:246-247`
- Repo locations: `pokemon_distort.py:15-23`, `pokemon_distort.py:40-53`, `pokemon_distort.py:67-69`
- Current behavior: the generator reinitializes `RandomState(seed)` for every file and all 809 source sprites are `120x120`, so the same Gaussian draw sequence is reused across the entire dataset.
- Why this matters: the paper currently describes the public data as one realized stochastic corruption path, but the implementation is stronger and more specific than that. The paired dataset is effectively built from one shared fixed-noise realization applied to every sprite, not independently sampled per item. That weakens the framing around stochastic supervision and should be stated explicitly.

2. The empirical section cannot support the paper's broader learnability claims because every reported metric is training-set only.
- Paper locations: `paper/main.tex:160-171`, `paper/main.tex:184-195`, `paper/main.tex:262-265`
- Repo locations: `train_pokemon_model.py:67-69`, `paper/scripts/generate_assets.py:420-421`
- Current behavior: both training and evaluation iterate over the same full dataset, and the paper reports those numbers without a holdout split or cross-domain check.
- Why this matters: the manuscript is careful in one sentence to say the results are not holdout results, but the surrounding language still reads as if the endpoint maps have been shown to "work" in a more general sense. As a publication review point, this is the main evidence gap.

3. The learned encoder is not yet justified as a scientific result because the forward map is already known exactly.
- Paper locations: `paper/main.tex:91-104`, `paper/main.tex:194-209`
- Repo locations: `pokemon_distort.py:15-23`, `paper/main.tex:72-86`
- Current behavior: the paper gives the exact forward operator, then evaluates a neural network for approximating that same operator.
- Why this matters: for the decoder, learning is the point. For the encoder, the exact algorithm is already available and cheaper than approximation. The paper needs either to reframe the encoder as an ablation or systems experiment, or to demote it from the core contribution list. In its current form, Table 1 makes the encoder look more scientifically meaningful than the setup supports.

4. Reproducibility is weaker than it should be because essential training details are missing from the manuscript.
- Paper locations: `paper/main.tex:160-169`
- Repo locations: `train_pokemon_model.py:41-52`, `train_pokemon_model.py:72-82`, `train_pokemon_model.py:117-124`
- Missing from the paper: optimizer choice, learning rate, weight decay, batch size, random seed, and the checkpoint-selection rule used for the reported metrics.
- Why this matters: the code makes these choices discoverable, but a paper reader should not have to inspect the training script to reconstruct the experiment. This is a straightforward paper fix, but it is important for technical clarity.

5. The mathematical section is broadly correct, but some notation and framing are too compressed for a research paper.
- Paper locations: `paper/main.tex:107-158`
- Specific issues:
  - The covariance term `(1 - alpha_t^2) I` is correct only after implicitly flattening the RGB tensor or treating coordinates independently; the dimension of `I` is never stated.
  - The phrase "signal energy surviving in RGB" at `paper/main.tex:141` really refers to the coefficient on the deterministic signal component, not the total endpoint energy, which is dominated by injected noise.
  - The paper moves between three objects without naming them cleanly enough: the stochastic family, the fixed realized dataset transform, and the stored clipped/quantized PNG endpoint.
- Why this matters: none of these points break the derivation, but they do make the section easier to misread than it needs to be.

## Open Questions / Follow-up

- If the paper is intended for publication outside the repository context, the title should probably back away from "image encryption" and emphasize stochastic corruption or learned reconstruction more directly. The body is more careful than the title.
- The abstract's "low-error endpoint regressors" language would be stronger if it foregrounded RGB-only metrics, since alpha preservation makes all-channel MAE look better than the actual RGB reconstruction difficulty.

## Short Summary

The draft is strongest when it explains why the current prototype is not a cryptosystem and when it derives the endpoint distribution before clipping. The main blockers are evidentiary rather than algebraic: the dataset uses one shared fixed-noise realization, all quantitative results are training-set fits, and the encoder task is not yet well motivated as a standalone scientific result. Tightening those points would make the manuscript substantially clearer and harder to misread.
