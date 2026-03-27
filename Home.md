Welcome to the alshicrypt-multimodal wiki.

## Documentation

- [Model architecture and math](Model)
- [Code review (2026-03-23)](Code-Review-2026-03-23)
- [Research paper draft](Research-Paper-Draft)
- [Research paper review (2026-03-23)](Research-Paper-Review-2026-03-23)

The research paper draft now also documents the pixel-space/endomorphism framing for the project: an image as a function from coordinates into normalized RGBA space `A = [0,1]^4`, with a long-term goal of learning an invertible endomorphism on that attribute space and extending the same idea to other media such as audio.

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

## UNetLike Architecture (`training/models.py`)

`UNetLike` is a compact 3-level U-Net-style CNN operating on 4-channel RGBA tensors.

Default constructor:

```python
UNetLike(in_channels=4, out_channels=4, base=48)
```

### Building blocks

- `ConvBlock(in_ch, out_ch)`:
  - `Conv2d(3x3, padding=1) -> BatchNorm2d -> ReLU`
  - `Conv2d(3x3, padding=1) -> BatchNorm2d -> ReLU`
- Downsampling is `MaxPool2d(2)`.
- Upsampling is `ConvTranspose2d(kernel_size=2, stride=2)`.
- Skip connections are channel-wise concatenations (`torch.cat(..., dim=1)`).
- Final layer is `Conv2d(1x1)` + `sigmoid`.

### Channel progression (base = 48)

- Encoder:
  - `down1`: `4 -> 48`
  - `down2`: `48 -> 96`
  - `down3`: `96 -> 192`
- Bottleneck:
  - `192 -> 384`
- Decoder:
  - `up3`: `384 -> 192`, concat skip from `down3` (192) => `384`, then `dec3`: `384 -> 192`
  - `up2`: `192 -> 96`, concat skip from `down2` (96) => `192`, then `dec2`: `192 -> 96`
  - `up1`: `96 -> 48`, concat skip from `down1` (48) => `96`, then `dec1`: `96 -> 48`
  - output: `48 -> 4` via `1x1` conv

### Spatial behavior

For an input `N x 4 x H x W` where `H` and `W` are divisible by `8` (default training uses `128`):

- three pooling steps reduce to `H/8 x W/8` at the bottleneck
- decoder upsamples back to `H x W`
- output shape matches input shape: `N x 4 x H x W`

### Why sigmoid output

Dataset tensors are loaded in `[0, 1]` float range, so `sigmoid` keeps predictions in that same range for L1 training.
