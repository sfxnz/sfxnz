![Local AI by Sufyan, @sfxnz. Open weights. One-command recipes. Real numbers.](assets/hero-banner.svg)

I push two NVIDIA DGX Sparks to the edge of local AI. I build serving recipes, quantize open weights with EXL3, and tune Blackwell kernels.

**[Browse the recipes](https://github.com/sfxnz/spark-recipes)** · [Check what fits](https://huggingface.co/spaces/sfxnz/dgx-spark-fit-explorer) · [Get the weights](https://huggingface.co/sfxnz) · [Follow on X](https://x.com/sfxnz)

## Pick a recipe

| Model | DGX Spark | Stack | Weights |
|---|---:|---|---|
| [DeepSeek V4.1 Flash 1214](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark) | 2 | vLLM · 2.780 bpw EXL3 | [Hugging Face](https://huggingface.co/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3) |
| [GLM 5.3 Flash](https://github.com/sfxnz/GLM-5.3-Flash-EXL3-4bpw-TensorFold-2x-DGX-Spark) | 2 | TensorFold · 4 bpw EXL3 | [Hugging Face](https://huggingface.co/sfxnz/GLM-5.3-Flash-EXL3-4bpw) |
| [Qwen4 35B A3B](https://github.com/sfxnz/Qwen4-35B-A3B-FP8-vLLM-DGX-Spark) | 1 | vLLM · FP8 | [Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) |
| [Inkling 2 Mini](https://github.com/sfxnz/Inkling-2-Mini-TensorFold-DGX-Spark) | 1 | TensorFold · NVFP4 | [Hugging Face](https://huggingface.co/thinkingmachines/Inkling-2-Mini) |

## Run DeepSeek on two Sparks

```bash
git clone https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark
cd DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark
./run.sh
```

[Round 48](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark/blob/main/docs/ROUND48_BREAKTHROUGH.md) reached **4,999.5 tok/s** on a cold 64K prompt. Startup took **50.7 s** with warmup. The packed KV pool used **3.5 GiB** per node for four 500K contexts.

[Verified prose decode](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark/tree/main/evidence) reached **39.6 tok/s** for one stream and **73.1 tok/s** total for four. Sparkline run `0my1qry287mk` used distinct prompts, `T=0.8`, thinking on, and zero swap.

## Tools

[**Sparkline**](https://github.com/sfxnz/sparkline) tracks GPU telemetry, plans capacity, and runs reproducible benchmarks. Try the demo on a machine with Docker.

```bash
docker run --rm -p 127.0.0.1:9701:9700 ghcr.io/sfxnz/sparkline --demo --demo-speed 6
```

[**Fit Explorer**](https://huggingface.co/spaces/sfxnz/dgx-spark-fit-explorer) compares weights and KV cache across recipes. [**L.A.I.L**](https://github.com/sfxnz/L.A.I.L) serves and evaluates models on local hardware.
