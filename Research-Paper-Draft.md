# Research Paper Draft

The current LaTeX draft paper lives under `paper/` in the repository.

Current manuscript title:

- `Learned Encrypter-Decrypter Models for Diffusion-Like Image Encryption: A Machine-Learning Approach Based on Stochastic Processes`

## Files

- `paper/main.tex`: main manuscript
- `paper/references.bib`: bibliography
- `paper/scripts/generate_assets.py`: regenerates figures and metric macros from the current dataset and checkpoints
- `paper/generated/metrics.tex`: generated LaTeX macros used by the manuscript
- `paper/figures/`: generated figures when assets are regenerated locally
- `restore_pokemon.py`: batch Decrypter inference script that reconstructs `pokemon_distorted/` into `pokemon_restored/`
- `alshicrypt-multimodal.wiki/figures/`: currently tracked figure copies used by the checked-in manuscript build
- `category_theory.text`: plain-text category-theoretic diagram for the tensor-algebra framing, with tensor morphisms and learned Encrypter/Decrypter maps
- `category_theory.tex`: standalone LaTeX version used to compile the tensor-algebra/category-theory diagram PDF
- `PAPER_SYNC.md`: canonical repo-paper sync workflow, including checkpoint, asset-generation, and compile steps

## Paper Focus

The draft explains:

- the pixel-level formalization in which an implemented RGBA pixel lies in discrete RGB plus alpha space `A = {0,...,255}^3 x [0,1]`
- how an image can be modeled as a function `i : Ω -> A` from a coordinate grid into that pixel space
- how the long-term research target can be described as an invertible endomorphism `F : A -> A`, lifted coordinatewise to an image operator
- how the paper now generalizes that image-specific endomorphism story into a tensor-algebra/category-theory framing with `x in V`, `T : V -> V`, and learned Encrypter/Decrypter maps
- how that same endomorphism framing can generalize beyond images to other media, including audio
- how the manuscript now includes the standalone tensor-algebra diagram as a main conceptual figure and uses it to connect the current image work to future audio, text, and other tensor-representable modalities
- how image and audio are framed as concrete understanding-building cases inside a more general modality-agnostic tensor-algebra program
- why the project moved from deterministic non-linear tensor morphisms to a stochastic process
- how privacy-sensitive image transport, including future healthcare use cases, motivates the Encrypter/Decrypter framing
- how a concrete `Mew (Original) -> Mew (Encrypted, in transit) -> Mew (Decrypted)` example illustrates the transport workflow
- how the abstract now uses the actual Decrypter reconstruction for Mew instead of reusing the original sprite as a placeholder output
- how the abstract Mew example is now regenerated from the 1000-epoch Decrypter checkpoint rather than an earlier weaker run
- how the repository can now regenerate a full `pokemon_restored/` directory of Decrypter reconstructions from the current paper-ready checkpoint set
- how the paper explicitly clarifies that the Encrypter is supposed to reproduce the distorted transit image rather than the original image
- how the qualitative figure now states explicitly that the last column is the current Decrypter reconstruction from the encrypted input, with much stronger color and edge recovery after the 1000-epoch continuation
- how the abstract uses Mew as a concrete "`Who's That Pokemon?`" example for learned encrypt/decrypt intuition
- how the abstract now includes a direct Mew original/encrypted/decrypted visual using the current repository-generated reconstruction
- how the abstract now also includes a playful "`Who's That Pokemon?`" panel with three distorted dataset sprites for the reader to guess
- how the current forward RGB corruption process is defined mathematically
- why the process is analyzable before clipping/quantization
- what the current experiments succeeded at
- why the current prototype is not yet a cryptographically reversible system
- how the answer key for the three distorted sprites is placed at the very end of the paper and now shows each original beside the 1000-epoch Decrypter output
- how the paper front matter now includes a direct link to the GitHub repository
- how the repository README now surfaces `paper/main.pdf` near the top as a prominent button for quick access

## Current Measured Findings

These values are generated from the present repository state:

- paired dataset size: `809`
- final signal attenuation coefficient: about `5.07e-12`
- final surviving signal energy coefficient: about `2.57e-23`
- encoded RGB saturation rate: about `65.7%`
- encoded/source RGB correlation: about `-0.0006`
- Encrypter dataset MAE: about `0.0000669`
- Decrypter dataset MAE: about `0.00395`

## Important Interpretation

The current paper draft is deliberately rigorous about limitations:

- the endomorphism `F : A -> A` framing is presented as the conceptual target for the research program, not as a claim that the current released PNG pipeline is already exactly invertible
- the manuscript now treats the implemented RGB space as discrete `8-bit` values and treats any `[0,1]` rescaling only as an internal neural-network parameterization
- the manuscript now uses `Encrypter` and `Decrypter` as the main paper terms, while noting that the repository CLI still exposes `encoder` and `decoder` stage names
- the current model learns RGB categorically as three `256`-way channel predictions and preserves alpha exactly from the input image
- extending the current discrete-RGB training from the short run to `200` and then `1000` epochs improved reconstruction materially, especially for the Decrypter
- the current image implementation is still limited to a discrete `8-bit` RGB lattice, and a continuous-color version would likely need a different output parameterization plus more diverse training data than the present sprite dataset
- the forward process is strongly information-destroying after clipping and 8-bit quantization
- alpha is preserved in the current implementation, so all-channel MAE is easier than RGB-only MAE
- the present public dataset is generated from a fixed seeded corruption path for reproducibility, and in the current repository that same seed is reused for every `120x120` sprite
- healthcare or other protected-image workflows are discussed as future secure application targets, not as claims that the present prototype is safe for PHI or clinical deployment
- the repository therefore supports a research prototype for learned stochastic image transport, not a production cryptosystem

## Review

- detailed paper review: [Research paper review (2026-03-23)](Research-Paper-Review-2026-03-23)

## Regeneration

From the repository root:

```powershell
python paper/scripts/generate_assets.py
```

Canonical paper-ready checkpoints live in `models/paper_eval/`. The repo, paper, and wiki are intended to stay aligned to that checkpoint set and the generated assets derived from it.

If restored qualitative examples are being reviewed outside the manuscript, they
should be regenerated with:

```powershell
python restore_pokemon.py --input-dir pokemon_distorted --output-dir pokemon_restored --checkpoint models/paper_eval/decoder_best.pt --overwrite
```

## Compile Status

The manuscript now compiles successfully with MiKTeX on this machine.

- output PDF: `paper/main.pdf`
- build sequence: `pdflatex -> bibtex -> pdflatex -> pdflatex`

If MiKTeX is installed but not on `PATH`, the working executable directory used here was:

`C:\Users\SamuelCavazos\AppData\Local\Programs\MiKTeX\miktex\bin\x64\`
