<p align="center">
  <img src="assets/hero-banner.svg" alt="sfxnz - Frontier Open-Weight LLM Inference on NVIDIA DGX Spark (GB10)" width="100%">
</p>

One-command local LLM serving recipes, EXL3 quantizations, and Blackwell `sm_121a` kernels for one or two NVIDIA DGX Spark (GB10) nodes. Every recipe boots with `./run.sh`, and every number links to measured hardware evidence.

> [!TIP]
> **Start here:**
> - [**spark-recipes**](https://github.com/sfxnz/spark-recipes): Full catalog of verified 1x and 2x NVIDIA DGX Spark serving recipes.
> - [**Sparkline**](https://github.com/sfxnz/sparkline): Self-hosted GPU telemetry, capacity planning, and reproducible LLM benchmarks. Try the live demo without a Spark:
>   `docker run --rm -p 127.0.0.1:9701:9700 ghcr.io/sfxnz/sparkline --demo --demo-speed 6`
> - [**Hugging Face EXL3 Packs & Fit Explorer**](https://huggingface.co/sfxnz): Pre-quantized EXL3 checkpoints and the interactive [DGX Spark Fit Explorer](https://huggingface.co/spaces/sfxnz/dgx-spark-fit-explorer).

### Featured Stack (Round 48)

> **Decode benchmark policy:** All public decode numbers are gated on **Non-Greedy Prose (`T = 0.7-1.0`, Thinking On)**. DeepSeek-V4.1-Flash-1214 is verified via Sparkline `llm-decode` (`0my1qry287mk`, `swap=0`); other recipes are pending re-measurement.

| Model | Hardware | Engine | Quant | Verified Prefill / Boot / KV | Decode (T=0.7-1.0, Thinking On) | Weights |
|---|---|---|---|---|---|---|
| [**DeepSeek-V4.1-Flash-1214**](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark) | 2x Spark, TP=2 | vLLM + `sm_121a` kernels | 2.780 bpw EXL3 | **5,000 tok/s** 64K cold prefill, **50.7 s** cold boot, **3.5 GiB** 4x500K packed KV | **39.6 tok/s** C1 / **73.1 tok/s** C4 prose (`T=0.8`, Thinking On) | [HF](https://huggingface.co/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3) |
| [**GLM-5.3-Flash EXL3 4bpw**](https://github.com/sfxnz/GLM-5.3-Flash-EXL3-4bpw-TensorFold-2x-DGX-Spark) | 2x Spark, TP=2 | TensorFold | 4.00 bpw EXL3 | 2x GB10 TP=2 EXL3 serving stack | Pending | [HF](https://huggingface.co/sfxnz/GLM-5.3-Flash-EXL3-4bpw) |
| [**Qwen4-35B-A3B-FP8**](https://github.com/sfxnz/Qwen4-35B-A3B-FP8-vLLM-DGX-Spark) | 1x Spark | vLLM | FP8 | Single-Spark FP8 + Apache-2.0 MTP stack | Pending | [HF](https://huggingface.co/Qwen) |
| [**Inkling-2-Mini**](https://github.com/sfxnz/Inkling-2-Mini-TensorFold-DGX-Spark) | 1x Spark | TensorFold | NVFP4 | Single-Spark NVFP4 TensorFold stack | Pending | [HF](https://huggingface.co/sfxnz) |

### Quick Launch (Flagship 763B on 2x DGX Spark)

```bash
git clone https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark
cd DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark && ./run.sh
```

### Ecosystem & Tools

- [**spark-recipes**](https://github.com/sfxnz/spark-recipes): Complete index of 1x and 2x DGX Spark recipes with hardware SOL comparisons.
- [**Sparkline**](https://github.com/sfxnz/sparkline): Live GPU telemetry, memory pressure alerts, and repeatable benchmark cards.
- [**DGX Spark Fit Explorer**](https://huggingface.co/spaces/sfxnz/dgx-spark-fit-explorer): Interactive memory, KV cache, and quantization planner for GB10 unified memory.
- [**L.A.I.L**](https://github.com/sfxnz/L.A.I.L): Serve and evaluate open-weight models on local hardware.

---

[X @sfxnz](https://x.com/sfxnz) · [Hugging Face](https://huggingface.co/sfxnz) · [spark-recipes](https://github.com/sfxnz/spark-recipes) · [Sparkline](https://github.com/sfxnz/sparkline)
