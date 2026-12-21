# Utraai — Live AI Model Pricing, VRAM & Benchmark Dataset

[![AI Models Tracked](https://utraai.com/badges/ai-models-count.svg)](https://utraai.com/rankings/ai-models/)
[![LLM Cost Calculator](https://utraai.com/badges/llm-cost-calculator.svg)](https://utraai.com/tools/llm-cost-calculator/)
[![Local LLM VRAM Calculator](https://utraai.com/badges/vram-calculator.svg)](https://utraai.com/tools/vram-calculator/)

Auto-updated weekly dataset of frontier and open-weights LLM pricing, context windows, and normalized task benchmarks maintained by [Utraai](https://utraai.com/).

- **Last Updated:** 2026-12-21
- **Models Tracked:** 36
- **Interactive Rankings:** [https://utraai.com/rankings/ai-models/](https://utraai.com/rankings/ai-models/)
- **LLM API Cost Calculator:** [https://utraai.com/tools/llm-cost-calculator/](https://utraai.com/tools/llm-cost-calculator/)
- **Local LLM VRAM & GPU Calculator:** [https://utraai.com/tools/vram-calculator/](https://utraai.com/tools/vram-calculator/)
- **Live No-Auth JSON API:** [https://utraai.com/api/v1/models.json](https://utraai.com/api/v1/models.json)

## Top 15 Models by Composite Intelligence Score

| Rank | Model | Provider | Score | Input $/1M | Output $/1M | Blended $/1M | Context | Open Weights |
| ---: | --- | --- | ---: | ---: | ---: | ---: | ---: | :---: |
| 1 | **Claude Fable 5.2** | Anthropic | 98/100 | $8.00 | $40.00 | $16.00 | 1000K | No |
| 2 | **GPT-6.3 Astra** | OpenAI | 97/100 | $8.00 | $40.00 | $16.00 | 1050K | No |
| 3 | **Gemini 4 Neon** | Google | 95/100 | $3.00 | $15.00 | $6.00 | 1049K | No |
| 4 | **Gemini Helium** | Google | 91/100 | $1.50 | $7.50 | $3.00 | 1049K | No |
| 5 | **Claude Opus 5.5** | Anthropic | 91/100 | $4.00 | $20.00 | $8.00 | 1000K | No |
| 6 | **Gemini 4 Carbon** | Google | 91/100 | $4.00 | $20.00 | $8.00 | 1049K | No |
| 7 | **GPT-6.2 Sol** | OpenAI | 90/100 | $2.00 | $10.00 | $4.00 | 1050K | No |
| 8 | **Claude Sonnet 5.5** | Anthropic | 88/100 | $2.00 | $10.00 | $4.00 | 1000K | No |
| 9 | **Gemini 4 Hydrogen** | Google | 86/100 | $1.50 | $7.50 | $3.00 | 1049K | No |
| 10 | **GPT-6.1 Terra** | OpenAI | 83/100 | $1.00 | $5.00 | $2.00 | 1050K | No |
| 11 | **Kimi K3.1 Pro** | Moonshot AI | 79/100 | $0.21 | $8.10 | $2.18 | 1049K | Yes |
| 12 | **MiniMax M4** | MiniMax | 79/100 | $0.80 | $3.10 | $1.38 | 1049K | No |
| 13 | **Muse Wonder** | Meta | 76/100 | $4.00 | $20.00 | $8.00 | 1049K | No |
| 14 | **Qwen4 Max** | Qwen | 75/100 | $1.42 | $4.27 | $2.13 | 1000K | No |
| 15 | **DeepSeek V4.1 Flash** | DeepSeek | 74/100 | $0.03 | $0.60 | $0.18 | 1049K | Yes |

## Files in This Repository

- `data/ai-models.json` — Full structured JSON dataset
- `data/ai-models.csv` — Flat CSV table ready for pandas, DuckDB, or Google Sheets

## Methodology

Pricing, context windows, and release dates sync automatically from the live OpenRouter public catalog. Scores normalize real Artificial Analysis (Intelligence, Engineering, Strategy & Ops, Finance) and Design Arena ELO benchmarks alongside 3:1 blended API cost.

## Deep-Dive Technical Guides

- [Liquid Neural Networks Shift Edge AI Inference Benchmarks](https://utraai.com/posts/liquid-neural-networks-shift-edge-ai-inference-benchmarks/)
- [Fine-Tuning Nemotron 3.5 for Fast Agent Handoffs Explained](https://utraai.com/posts/fine-tuning-nemotron-3-5-for-fast-agent-handoffs-explained/)
- [FP8 vs INT4 Quantization for Production LLM Serving](https://utraai.com/posts/fp8-vs-int4-quantization-llm-serving-fp8-vs-int4-explained/)
- [Open Weight Vs Managed LLM Total Cost Of Ownership](https://utraai.com/posts/open-weight-vs-managed-llm-total-cost-of-ownership/)
- [Google Unveils Titanium: Can Frontier AI Stop Zero-Days?](https://utraai.com/posts/google-unveils-titanium-can-frontier-ai-stop-zero-days/)
- [Frontier Decision Model: Inside Next-Gen AI Explained Simply](https://utraai.com/posts/frontier-decision-model-inside-next-gen-ai-explained-simply/)

## License & Attribution

Published under **CC-BY 4.0**. Free to use in benchmarks, papers, dashboards, and tutorials with link attribution to [Utraai](https://utraai.com/rankings/ai-models/).
