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
- `alshicrypt-multimodal.wiki/figures/`: currently tracked figure copies used by the checked-in manuscript build
- `category_theory.text`: plain-text category-theoretic diagram for the tensor-algebra framing, with tensor morphisms and learned Encrypter/Decrypter maps
- `category_theory.tex`: standalone LaTeX version used to compile the tensor-algebra/category-theory diagram PDF
- `PAPER_SYNC.md`: canonical repo-paper sync workflow, including checkpoint, asset-generation, and compile steps

## Paper Focus

The draft explains:

- the pixel-level formalization in which an RGBA pixel lies in normalized space `A = [0,1]^4`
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
- how the paper explicitly clarifies that the Encrypter is supposed to reproduce the distorted transit image rather than the original image
- how the qualitative figure now states explicitly that the last column is the current Decrypter reconstruction from the encrypted input, with recognizable geometry but softer detail than the original
- how the abstract uses Mew as a toy "`Who's That Pokemon?`" example for learned encrypt/decrypt intuition
- how the abstract now includes a direct Mew original/encrypted/decrypted toy visual using the existing repository images
- how the abstract now also includes a playful "`Who's That Pokemon?`" panel with three distorted dataset sprites for the reader to guess
- how the current forward RGB corruption process is defined mathematically
- why the process is analyzable before clipping/quantization
- what the current experiments succeeded at
- why the current prototype is not yet a cryptographically reversible system
- how the answer key for the three distorted sprites is placed at the very end of the paper

## Current Measured Findings

These values are generated from the present repository state:

- paired dataset size: `809`
- final signal attenuation coefficient: about `5.07e-12`
- final surviving signal energy coefficient: about `2.57e-23`
- encoded RGB saturation rate: about `65.7%`
- encoded/source RGB correlation: about `-0.0006`
- Encrypter dataset MAE: about `0.00456`
- Decrypter dataset MAE: about `0.01763`

## Important Interpretation

The current paper draft is deliberately rigorous about limitations:

- the endomorphism `F : A -> A` framing is presented as the conceptual target for the research program, not as a claim that the current released PNG pipeline is already exactly invertible
- the manuscript now uses normalized `[0,1]` tensor notation consistently, with `8-bit` values discussed only as PNG storage and quantization
- the manuscript now uses `Encrypter` and `Decrypter` as the main paper terms, while noting that the repository CLI still exposes `encoder` and `decoder` stage names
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

## Compile Status

The manuscript now compiles successfully with MiKTeX on this machine.

- output PDF: `paper/main.pdf`
- build sequence: `pdflatex -> bibtex -> pdflatex -> pdflatex`

If MiKTeX is installed but not on `PATH`, the working executable directory used here was:

`C:\Users\SamuelCavazos\AppData\Local\Programs\MiKTeX\miktex\bin\x64\`
