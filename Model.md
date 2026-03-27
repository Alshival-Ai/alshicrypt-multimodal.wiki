# Model: UNetLike

This page documents the model used by `train_pokemon_model.py` and how data flows through it.

## What It Learns

The same architecture is trained in two modes:

- `encoder`: learn `Original -> Encrypted` (`Encrypter` in the paper)
- `decoder`: learn `Encrypted -> Original` (`Decrypter` in the paper)

The network is `UNetLike(in_channels=4, out_channels=4, base=48)` from `training/models.py`.

## Mermaid: End-to-End Data Flow

```mermaid
flowchart TD
    X["Input x<br/>(N,4,H,W)"]

    D1["down1: ConvBlock<br/>4 -> 48"]
    P1["MaxPool2d(2)"]
    D2["down2: ConvBlock<br/>48 -> 96"]
    P2["MaxPool2d(2)"]
    D3["down3: ConvBlock<br/>96 -> 192"]
    P3["MaxPool2d(2)"]
    B["bottleneck: ConvBlock<br/>192 -> 384"]

    U3["up3: ConvTranspose2d<br/>384 -> 192"]
    C3["concat(u3, d3)<br/>384 ch"]
    DC3["dec3: ConvBlock<br/>384 -> 192"]

    U2["up2: ConvTranspose2d<br/>192 -> 96"]
    C2["concat(u2, d2)<br/>192 ch"]
    DC2["dec2: ConvBlock<br/>192 -> 96"]

    U1["up1: ConvTranspose2d<br/>96 -> 48"]
    C1["concat(u1, d1)<br/>96 ch"]
    DC1["dec1: ConvBlock<br/>96 -> 48"]

    OUT["1x1 Conv: 48 -> 4"]
    SIG["sigmoid"]
    Y["Output y_hat<br/>(N,4,H,W)"]

    X --> D1 --> P1 --> D2 --> P2 --> D3 --> P3 --> B --> U3 --> C3 --> DC3 --> U2 --> C2 --> DC2 --> U1 --> C1 --> DC1 --> OUT --> SIG --> Y
    D3 -. skip .-> C3
    D2 -. skip .-> C2
    D1 -. skip .-> C1
```

## Layer Math

### ConvBlock

Each `ConvBlock(in_ch, out_ch)` applies:

1. `z1 = ReLU(BN(Conv3x3(x)))`
2. `z2 = ReLU(BN(Conv3x3(z1)))`
3. return `z2`

Because both convolutions use `kernel=3, padding=1`, spatial size is preserved inside each block.

## Full Forward Equations

Let `P` be `MaxPool2d(2)`, `U_i` be transposed-conv upsampling, and `F_i` be ConvBlocks.

1. `d1 = F1(x)`
2. `d2 = F2(P(d1))`
3. `d3 = F3(P(d2))`
4. `b = Fb(P(d3))`
5. `u3 = Fd3(cat(U3(b), d3))`
6. `u2 = Fd2(cat(U2(u3), d2))`
7. `u1 = Fd1(cat(U1(u2), d1))`
8. `y_hat = sigmoid(Conv1x1(u1))`

## Tensor Shapes (Default `image_size=128`)

For one sample (`N=1`):

- input: `(1, 4, 128, 128)`
- `d1`: `(1, 48, 128, 128)`
- `d2`: `(1, 96, 64, 64)`
- `d3`: `(1, 192, 32, 32)`
- bottleneck: `(1, 384, 16, 16)`
- `u3` after decode: `(1, 192, 32, 32)`
- `u2` after decode: `(1, 96, 64, 64)`
- `u1` after decode: `(1, 48, 128, 128)`
- output: `(1, 4, 128, 128)`

Constraint: `H` and `W` should be divisible by `2^3 = 8` for clean down/up symmetry.

## Parameter Count

With default settings (`in=4, out=4, base=48`):

- total trainable parameters: `4,335,508`

## Data Pipeline and Target Space

From `training/pokemon_pairs.py`:

- images are loaded as `RGBA`
- resized to `image_size x image_size` with bilinear interpolation
- converted to float tensors in `[0,1]`
- layout converted from `HWC` to `CHW`

This is why final `sigmoid` is used: predictions are constrained to `[0,1]`, matching the target range.

## Objective and Metrics

Training uses `L1Loss`:

- per-batch objective: `L = mean(|y_hat - y|)`

Evaluation (`dataset_mae`) computes:

- `MAE = sum(|y_hat - y|) / num_elements`

Because the metric and objective are both absolute-error based, optimization is directly aligned with the reported metric.

## Optimization Details

From `train_pokemon_model.py`:

- optimizer: `AdamW(lr=1e-3, weight_decay=1e-5)`
- mixed precision on CUDA via `autocast` + `GradScaler`
- deterministic seed setup for CPU/CUDA RNG
- checkpointing each epoch updates `<stage>_last.pt`
- when MAE improves, it also updates `<stage>_best.pt`
- when MAE improves, it also regenerates `<stage>_best.ts` (TorchScript trace)

## Relation to Distortion Process

The distortion script applies iterative stochastic noise to RGB channels:

- `x_t = sqrt(1 - beta_t) * x_{t-1} + sqrt(beta_t) * eps_t`, where `eps_t ~ N(0, I)`

The model does not simulate this process step-by-step.
Instead, it learns a direct supervised mapping between paired images created by that process.

## Architecture Re-evaluation (2026-03-14)

Short experiments were run on GPU (`RTX 5070`) with `809` pairs and `image_size=128`.

### Measured Results

- in-script run (current `train_pokemon_model.py`, no holdout split), `20` epochs:
- in-script encoder best dataset MAE: `0.03785831`
- in-script decoder best dataset MAE: `0.03638601`
- holdout run (80/20 split), `20` epochs:
- holdout encoder best validation MAE: `0.03914267`
- holdout decoder best validation MAE: `0.03518065`

### What the Math Implies

Using default distortion settings (`steps=1000, beta_start=5e-4, beta_end=1e-1`):

- effective signal multiplier after all steps:  
  `alpha = product_t sqrt(1 - beta_t) ~= 5.07e-12`

This means RGB signal from the original image is almost completely suppressed before PNG clipping.

Observed on current distorted dataset:

- average RGB correlation between original and encoded: about `-0.0006` (near zero)
- encoded RGB saturation rate (`0` or `1` after clipping): about `65.7%`
- alpha channel MAE between original and encoded: `0.0` (alpha is preserved exactly)

### Recommendation for This Application

- A transformer is not the first choice here. With `809` images and a deterministic paired mapping, a CNN/ResUNet is more data-efficient and stable.
- The current `UNetLike` is adequate as a baseline and already reaches low MAE quickly.
- If the goal is exact reversible encryption/decryption, the current stochastic+clipping process is the blocker, not model capacity.
- To target true reversibility, use an invertible transformation process (or an invertible model family such as normalizing flows) and avoid clipping/quantization inside the transform.

## Code Map

- architecture: `training/models.py`
- dataset and pair loading: `training/pokemon_pairs.py`
- training loop and export: `train_pokemon_model.py`
- distortion data generation: `pokemon_distort.py`
