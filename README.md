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

Replace `your-worker-ssh-alias` with the SSH destination of the second Spark. If you are upgrading, run `./stop.sh` in the original checkout before updating. [Check the setup guide](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark#quick-start).

```bash
git clone https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark
cd DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark
export WORKER_HOST="your-worker-ssh-alias"
./run.sh
```

The [current recipe](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark) checks both Sparks before launch. Each node reserves **3.5 GiB** for the KV cache. In the [Round 48 tests](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark/blob/5b937ff3b829fdd7c183a32d464491d022f5b911/docs/ROUND48_BREAKTHROUGH.md), four requests each retrieved the correct answer from **47,641 input tokens**. Four full 500K sessions remain unverified.

Earlier builds reached **4,999.5 tok/s** on a cold 64K prompt and started in **50.7 s** with warmup. [Sparkline run `0my1qry287mk`](https://github.com/sfxnz/DeepSeek-V4.1-Flash-1214-EXL3-2.78bpw-vLLM-2x-DGX-Spark/blob/5b937ff3b829fdd7c183a32d464491d022f5b911/evidence/0my1qry287mk.json) measured **39.6 tok/s** for one stream and **73.1 tok/s** across four. The prose run requested T=0.8 with thinking on. The effective temperature was not recorded.

## Tools

[**Sparkline**](https://github.com/sfxnz/sparkline) tracks GPU telemetry, plans capacity, and runs reproducible benchmarks. Try the demo on a machine with Docker.

```bash
docker run --rm -p 127.0.0.1:9701:9700 ghcr.io/sfxnz/sparkline --demo --demo-speed 6
```

[**Fit Explorer**](https://huggingface.co/spaces/sfxnz/dgx-spark-fit-explorer) compares weights and KV cache across recipes. [**L.A.I.L**](https://github.com/sfxnz/L.A.I.L) serves and evaluates models on local hardware.
