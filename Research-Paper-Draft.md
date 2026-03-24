# Research Paper Draft

The current LaTeX draft paper lives under `paper/` in the repository.

Current manuscript title:

- `Learned Encoder-Decoder Models for Diffusion-Like Image Encryption: A Machine-Learning Approach Based on Stochastic Processes`

## Files

- `paper/main.tex`: main manuscript
- `paper/references.bib`: bibliography
- `paper/scripts/generate_assets.py`: regenerates figures and metric macros from the current dataset and checkpoints
- `paper/generated/metrics.tex`: generated LaTeX macros used by the manuscript
- `paper/figures/`: generated figures

## Paper Focus

The draft explains:

- why the project moved from deterministic non-linear tensor morphisms to a stochastic process
- how privacy-sensitive image transport, including future healthcare use cases, motivates the encoder/decoder framing
- how a concrete `Mew (Original) -> Mew (Encrypted, in transit) -> Mew (Decrypted)` example illustrates the transport workflow
- how the abstract uses Mew as a toy "`Who's That Pokemon?`" example for learned encrypt/decrypt intuition
- how the abstract now includes a direct Mew original/encrypted/decrypted toy visual using the existing repository images
- how the current forward RGB corruption process is defined mathematically
- why the process is analyzable before clipping/quantization
- what the current experiments succeeded at
- why the current prototype is not yet a cryptographically reversible system

## Current Measured Findings

These values are generated from the present repository state:

- paired dataset size: `809`
- final signal attenuation coefficient: about `5.07e-12`
- final surviving signal energy coefficient: about `2.57e-23`
- encoded RGB saturation rate: about `65.7%`
- encoded/source RGB correlation: about `-0.0006`
- encoder dataset MAE: about `0.03786`
- decoder dataset MAE: about `0.03639`

## Important Interpretation

The current paper draft is deliberately rigorous about limitations:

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

## Compile Status

The manuscript now compiles successfully with MiKTeX on this machine.

- output PDF: `paper/main.pdf`
- build sequence: `pdflatex -> bibtex -> pdflatex -> pdflatex`

If MiKTeX is installed but not on `PATH`, the working executable directory used here was:

`C:\Users\SamuelCavazos\AppData\Local\Programs\MiKTeX\miktex\bin\x64\`
