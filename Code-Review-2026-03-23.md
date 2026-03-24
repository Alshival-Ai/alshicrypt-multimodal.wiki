# Code Review - 2026-03-23

Scope reviewed:
- `pokemon_distort.py`
- `prepare_training_pairs.py`
- `train_pokemon_model.py`
- `training/models.py`
- `training/pokemon_pairs.py`

## Confirmed Issues

1) Distortion seed is reused for every file
- Location: `pokemon_distort.py`
- Current behavior: each file call uses the same `args.seed`, so duplicate source images produce byte-identical distorted outputs.
- Repro:
  - duplicate one PNG as `a.png` and `b.png`
  - run `python pokemon_distort.py --input-dir <dir> --output-dir <out> --steps 10 --seed 17 --overwrite`
  - hashes for `a.png` and `b.png` are identical
- Impact: contradicts "`per-file seeds are derived`" help text and reduces per-sample stochastic diversity.

2) Output file naming can silently overwrite data
- Location: `pokemon_distort.py`
- Current behavior: output path is `out_root / in_file.name`.
- Impact: if two input files in different subdirectories share a filename, later files overwrite earlier outputs without warning.

3) Pair building can silently drop/replace samples on stem collisions
- Location: `training/pokemon_pairs.py`
- Current behavior: `dict` keyed by `p.stem` for originals and encoded files.
- Impact: if two files share the same stem, one replaces the other in the map; pair count and mapping become incorrect with no error.

4) Invalid image sizes fail late at runtime
- Location: `train_pokemon_model.py` and `training/models.py`
- Current behavior: no upfront validation for U-Net down/up divisibility; non-multiples of 8 crash during concat.
- Repro:
  - `python train_pokemon_model.py --stage encoder --image-size 127 ...`
  - runtime error: tensor size mismatch in skip concatenation

## Operational Notes

- Current dataset state check (2026-03-23):
  - original PNG count: `809`
  - distorted PNG count: `809`
  - duplicate filename/stem count in current `pokemon/`: `0`
- Even with zero collisions in current data, collision handling should still be hardened for future datasets.
