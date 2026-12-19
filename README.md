# sfxnz

**2× NVIDIA DGX Spark (GB10) · Open Weights · One-Command Local AI**

Runnable recipes, EXL3 quantizations, and measured numbers for frontier open-weight models on one or two DGX Sparks. Every recipe boots with `./run.sh`, and every number comes from a published evidence file.

```bash
git clone https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark
cd DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark && ./run.sh
```

---

### Recipes

| Model | Hardware | Engine | Quant | C1 decode | Weights |
|---|---|---|---|---:|---|
| [DeepSeek-V4.1-Flash-1214](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark) | 2× Spark, TP=2 | vLLM + vllm-exl3 | 2.780 bpw per-expert mixed-K MCG EXL3 | 49.28 tok/s greedy prose | [HF](https://huggingface.co/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3) |
| [DeepSeek-V4.1-Flash-1017](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1017-EXL3-2.7bpw-vLLM-2x-DGX-Spark) | 2× Spark, TP=2 | vLLM + vllm-exl3 | 2.70 bpw mixed-K MCG EXL3 | 53.9 tok/s greedy prose | [HF](https://huggingface.co/sfxnz/DeepSeek-V4.1-Flash-1017-EXL3) |
| [DeepSeek-V4.1-Flash](https://github.com/sfxnz/DeepSeek-V4.1-Flash-EXL3-vLLM-2x-DGX-Spark) | 2× Spark, TP=2 | vLLM + vllm-exl3 | 2.0 bpw MCG EXL3 (Viterbi re-encode) | 43.73 tok/s prose_long | [HF](https://huggingface.co/sfxnz/DeepSeek-V4.1-Flash-EXL3) |
| [GLM-5.3-Flash EXL3 4bpw](https://github.com/sfxnz/GLM-5.3-Flash-EXL3-4bpw-TensorFold-2x-DGX-Spark) | 2× Spark, TP=2 | TensorFold (patched) | 4.00 bpw MCG EXL3 | 40.30 tok/s prose (strict T=1.0) | [HF](https://huggingface.co/sfxnz/GLM-5.3-Flash-EXL3-4bpw) |
| [GLM-5.3-Flash NVFP4](https://github.com/sfxnz/GLM-5.3-Flash-NVFP4-vLLM-2x-DGX-Spark) | 2× Spark, TP=2 | vLLM | NVFP4 | 30.04 tok/s prose | [nvidia](https://huggingface.co/nvidia/GLM-5.3-Flash-NVFP4) |

The full index, including the 1× Spark recipes, lives in [spark-recipes](https://github.com/sfxnz/spark-recipes). C1 decode is the single-stream prose figure each recipe README publishes; harness details are in each repo.

### EXL3 packs

[DeepSeek-V4.1-Flash-1214-EXL3](https://huggingface.co/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3) · [DeepSeek-V4.1-Flash-1017-EXL3](https://huggingface.co/sfxnz/DeepSeek-V4.1-Flash-1017-EXL3) · [DeepSeek-V4.1-Flash-EXL3](https://huggingface.co/sfxnz/DeepSeek-V4.1-Flash-EXL3) · [GLM-5.3-Flash-EXL3-4bpw](https://huggingface.co/sfxnz/GLM-5.3-Flash-EXL3-4bpw)

### Tools

- [**sparkline**](https://github.com/sfxnz/sparkline): self-hosted live telemetry, alerts, and benchmarks for DGX Spark clusters. Try the demo with no Spark: `docker run --rm -p 127.0.0.1:9701:9700 ghcr.io/sfxnz/sparkline --demo`
- [**L.A.I.L**](https://github.com/sfxnz/L.A.I.L): serve and eval any model on your own hardware.
- [**spark-recipe-template**](https://github.com/sfxnz/spark-recipe-template): the recipe skeleton (`recipe.yaml` as source of truth, render-check CI, evidence rule).

---

[X @sfxnz](https://x.com/sfxnz) · [Hugging Face](https://huggingface.co/sfxnz) · [All recipes](https://github.com/sfxnz/spark-recipes)
