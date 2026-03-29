Welcome to the alshicrypt-multimodal wiki.

## Documentation

- [Model architecture and math](Model)
- [Code review (2026-03-23)](Code-Review-2026-03-23)
- [Research paper draft](Research-Paper-Draft)
- [Research paper review (2026-03-23)](Research-Paper-Review-2026-03-23)

The research paper draft now documents the pixel-space/endomorphism framing in a way that matches the current code: an image as a function from coordinates into a discrete RGB plus alpha space `A = {0,...,255}^3 x [0,1]`, with a long-term goal of learning an invertible endomorphism on that attribute space and extending the same idea to other media such as audio.
That discrete RGB formulation is currently a practical fit for the PNG sprite dataset, but a future continuous-color version would likely require a richer output model and substantially more training data.

## Current Workflow

### 1) Generate distorted dataset

Batch distortion script:

```powershell
python pokemon_distort.py
```

Useful explicit args:

```powershell
python pokemon_distort.py --input-dir pokemon --output-dir pokemon_distorted --steps 1000 --beta-start 5e-4 --beta-end 1e-1 --seed 17
```

Notes:
- Reads PNG files recursively under `pokemon/`.
- Writes distorted PNG files to `pokemon_distorted/`.
- Skips existing outputs unless `--overwrite` is passed.
- Preserves alpha channel if present.

### 2) Prepare training pairs

```powershell
python prepare_training_pairs.py --original-root pokemon --encoded-root pokemon_distorted --out-csv models/pokemon_pairs.csv
```

### 3) Train models

Paper and user-facing docs call the forward model the `Encrypter` and the reverse model the `Decrypter`. The CLI still uses `--stage encoder` and `--stage decoder`.

Train Encrypter (`Original -> Encrypted`):

```powershell
python train_pokemon_model.py --stage encoder --original-root pokemon --encoded-root pokemon_distorted --epochs 500 --target-mae 0.0
```

Train Decrypter (`Encrypted -> Original`):

```powershell
python train_pokemon_model.py --stage decoder --original-root pokemon --encoded-root pokemon_distorted --epochs 500 --target-mae 0.0
```

Outputs saved in `models/`:
- `encoder_best.pt`
- `encoder_best.ts`
- `encoder_last.pt`
- `decoder_best.pt`
- `decoder_best.ts`
- `decoder_last.pt`

### 4) Restore distorted sprites

```powershell
python restore_pokemon.py --input-dir pokemon_distorted --output-dir pokemon_restored --checkpoint models/paper_eval/decoder_best.pt --overwrite
```

This produces reconstructed qualitative outputs in `pokemon_restored/`.

## Discrete RGB Architecture (`training/models.py`)

`DiscreteRGBUNet` is a compact 3-level U-Net-style CNN operating on 4-channel RGBA tensors.

Default constructor:

```python
DiscreteRGBUNet(in_channels=4, base=64, rgb_bins=256)
```

### Building blocks

- `ConvBlock(in_ch, out_ch)`:
  - `Conv2d(3x3, padding=1) -> BatchNorm2d -> ReLU`
  - `Conv2d(3x3, padding=1) -> BatchNorm2d -> ReLU`
- Downsampling is `MaxPool2d(2)`.
- Upsampling is `ConvTranspose2d(kernel_size=2, stride=2)`.
- Skip connections are channel-wise concatenations (`torch.cat(..., dim=1)`).
- Final layer is `Conv2d(1x1)` producing `3 * 256` RGB logits.

### Channel progression (base = 64)

- Encoder:
  - `down1`: `4 -> 64`
  - `down2`: `64 -> 128`
  - `down3`: `128 -> 256`
- Bottleneck:
  - `256 -> 512`
- Decoder:
  - `up3`: `512 -> 256`, concat skip from `down3` (256) => `512`, then `dec3`: `512 -> 256`
  - `up2`: `256 -> 128`, concat skip from `down2` (128) => `256`, then `dec2`: `256 -> 128`
  - `up1`: `128 -> 64`, concat skip from `down1` (64) => `128`, then `dec1`: `128 -> 64`
  - output: `64 -> 768` via `1x1` conv

### Spatial behavior

For an input `N x 4 x H x W` where `H` and `W` are divisible by `8` (default paper training uses `120`):

- three pooling steps reduce to `H/8 x W/8` at the bottleneck
- decoder upsamples back to `H x W`
- logits shape is `N x 3 x 256 x H x W`

### Output interpretation

The network predicts three independent categorical distributions:

- `R`: `256` logits
- `G`: `256` logits
- `B`: `256` logits

Alpha is preserved from the input image and is not predicted by the network.
