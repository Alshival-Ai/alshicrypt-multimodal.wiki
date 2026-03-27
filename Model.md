# Model: DiscreteRGBUNet

This page documents the current model used by `train_pokemon_model.py` and how data flows through it.

## What It Learns

The same architecture is trained in two modes:

- `encoder`: learn `Original -> Encrypted` (`Encrypter` in the paper)
- `decoder`: learn `Encrypted -> Original` (`Decrypter` in the paper)

The network is `DiscreteRGBUNet(in_channels=4, base=64, rgb_bins=256)` from `training/models.py`.

## Output Space

The model does not regress a continuous `RGBA` tensor directly.

- input: `RGBA` tensor in float form for convolutional processing
- output: three independent `256`-way categorical distributions for `R`, `G`, and `B`
- alpha: preserved exactly from the input image and copied into the final output

So the implemented image-value semantics are:

- `RGB in {0,...,255}^3`
- `alpha` preserved rather than learned

## Architecture

`DiscreteRGBUNet` uses a shared U-Net backbone plus a discrete RGB head:

1. `UNetBackbone(in_channels=4, base=64)`
2. `1x1 Conv: 64 -> 3 * 256`
3. reshape to `(N, 3, 256, H, W)`

The backbone is still a compact 3-level U-Net:

- `down1`: `4 -> 64`
- `down2`: `64 -> 128`
- `down3`: `128 -> 256`
- bottleneck: `256 -> 512`
- decoder mirrors the encoder with skip connections

Spatial constraint:

- `H` and `W` should be divisible by `8`
- current paper training uses `120 x 120`

## Data Pipeline and Targets

From `training/pokemon_pairs.py`:

- images are loaded as `RGBA`
- resized to `image_size x image_size`
- converted to float tensors in `[0,1]` for model input
- target RGB values are converted to integer class labels in `0..255`
- source alpha is returned separately so it can be preserved exactly

For training pairs:

- Encrypter: `(original, transformed)`
- Decrypter: `(transformed, original)`

## Objective and Metrics

Training uses categorical RGB loss:

- one cross-entropy term for `R`
- one cross-entropy term for `G`
- one cross-entropy term for `B`
- final loss is the average of those three channel losses

Evaluation still reports MAE after:

1. taking `argmax` over each RGB channel
2. converting predicted RGB classes back to `0..255`
3. rescaling to `[0,1]` for numeric comparison
4. recomposing with the preserved alpha channel

## Relation to the Distortion Process

The distortion script still applies iterative stochastic noise to RGB channels:

- `x_t = sqrt(1 - beta_t) * x_{t-1} + sqrt(beta_t) * eps_t`

Then the result is clipped and quantized to `8-bit` PNG values.

That means the current dataset is ultimately discrete in RGB even though the pre-PNG stochastic process is continuous. The updated model matches that stored discrete endpoint more directly than the older continuous-regression setup.

## Code Map

- architecture: `training/models.py`
- dataset and pair loading: `training/pokemon_pairs.py`
- training loop and export: `train_pokemon_model.py`
- decoder restore pass: `restore_pokemon.py`
- distortion data generation: `pokemon_distort.py`
