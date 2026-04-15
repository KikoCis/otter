# 🦦 Otter — Gemma 4 31B Layer & Quantization Study

Empirical study of Gemma 4 31B Instruct: which transformer layers are redundant, which quantizations preserve quality, and the Pareto frontier below 3 BPW.

**Live site**: https://otter.utopiaia.com (coming soon)
**GitHub Pages**: https://kikocis.github.io/otter/

## Results

- **Unsloth UD-IQ3_XXS (11.84 GB)** wins NL2Bash: F1 85.06%, beats f16 baseline
- **Unsloth UD-IQ2_M (10.75 GB)** matches f16 quality at 5.7× smaller — +25.4 F1 points over standard Q2_K
- **Q2_K collapses on Gemma 4**: F1 drops to 58.6% due to architecture sensitivity
- **Layer pruning (Otter v3, 58 layers)** is dominated by dynamic quantization on this benchmark

## Resources

- 🤗 [Base IQ3_XS model (Kiko)](https://huggingface.co/KikoCis/gemma-4-31b-it-IQ3_XS-GGUF)
- 🤗 [Otter v3 pruned (58 layers)](https://huggingface.co/KikoCis/gemma-4-31b-otter-v3-GGUF)
- 📊 [Raw study data + scripts](https://huggingface.co/datasets/KikoCis/gemma4-31b-layer-study)
- 🏆 [Unsloth Dynamic 2.0 (winners)](https://huggingface.co/unsloth/gemma-4-31B-it-GGUF)

## Methodology

3-phase layer analysis:
- **Phase A** — Block Influence (BI): per-layer residual stream modification
- **Phase B** — Logit Lens: where does the model commit to an answer?
- **Phase C** — Single-layer ablation: measure perplexity delta when a layer is removed

Benchmark: NL2Bash 50-example subset from the official Stanford/Tellina test split.

## License

Apache 2.0 (matching base Gemma 4 license).
