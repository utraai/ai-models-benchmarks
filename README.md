# Utraai — Live AI Model Pricing, VRAM & Benchmark Dataset

[![AI Models Tracked](https://utraai.com/badges/ai-models-count.svg)](https://utraai.com/rankings/ai-models/)
[![LLM Cost Calculator](https://utraai.com/badges/llm-cost-calculator.svg)](https://utraai.com/tools/llm-cost-calculator/)
[![Local LLM VRAM Calculator](https://utraai.com/badges/vram-calculator.svg)](https://utraai.com/tools/vram-calculator/)

Auto-updated weekly dataset of frontier and open-weights LLM pricing, context windows, and normalized task benchmarks maintained by [Utraai](https://utraai.com/).

- **Last Updated:** 2026-12-18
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
| 4 | **GPT-6.2 Astra** | OpenAI | 95/100 | $8.00 | $40.00 | $16.00 | 1050K | No |
| 5 | **Gemini 4 Carbon** | Google | 93/100 | $4.00 | $20.00 | $8.00 | 1049K | No |
| 6 | **Claude Opus 5.5** | Anthropic | 92/100 | $4.00 | $20.00 | $8.00 | 1000K | No |
| 7 | **GPT-6.2 Sol** | OpenAI | 90/100 | $2.00 | $10.00 | $4.00 | 1050K | No |
| 8 | **GPT-6 Astra** | OpenAI | 90/100 | $10.00 | $50.00 | $20.00 | 1050K | No |
| 9 | **GPT-6.1 Sol** | OpenAI | 88/100 | $2.00 | $10.00 | $4.00 | 1050K | No |
| 10 | **Claude Sonnet 5.5** | Anthropic | 88/100 | $2.00 | $10.00 | $4.00 | 1000K | No |
| 11 | **Gemini 4 Hydrogen** | Google | 88/100 | $1.50 | $7.50 | $3.00 | 1049K | No |
| 12 | **GPT-6.1 Terra** | OpenAI | 85/100 | $1.00 | $5.00 | $2.00 | 1050K | No |
| 13 | **Gemini 4 Argon** | Google | 85/100 | $4.00 | $20.00 | $8.00 | 1049K | No |
| 14 | **Claude Fable 5.1** | Anthropic | 84/100 | $10.00 | $50.00 | $20.00 | 1000K | No |
| 15 | **Kimi K3.1 Pro** | Moonshot AI | 81/100 | $0.21 | $8.10 | $2.18 | 1049K | Yes |

## Files in This Repository

- `data/ai-models.json` — Full structured JSON dataset
- `data/ai-models.csv` — Flat CSV table ready for pandas, DuckDB, or Google Sheets

## Methodology

Pricing, context windows, and release dates sync automatically from the live OpenRouter public catalog. Scores normalize real Artificial Analysis (Intelligence, Engineering, Strategy & Ops, Finance) and Design Arena ELO benchmarks alongside 3:1 blended API cost.

## Deep-Dive Technical Guides

- [Frontier Decision Model: Inside Next-Gen AI Explained Simply](https://utraai.com/posts/frontier-decision-model-inside-next-gen-ai-explained-simply/)
- [Why Cyera Bagged $1B to Secure AI Agents Explained Simply](https://utraai.com/posts/why-cyera-bagged-1b-to-secure-ai-agents-explained-simply/)
- [State AGs Turn Old Torts into Frontier AI Regulation](https://utraai.com/posts/state-ags-turn-old-torts-into-frontier-ai-regulation/)
- [LiteRT-LM Shrinks Qwen4-35B to 10 GiB on 16GB Consumer GPUs](https://utraai.com/posts/litert-lm-shrinks-qwen4-35b-to-10-gib-on-16gb-consumer-gpus/)
- [Qwen3.8-27B Setup Guide: Best Local Stack & VRAM Sizing](https://utraai.com/pillar/qwen-3-8-27b-setup-guide-best-local-stack-vram-sizing/)
- [How Diffusion Large Language Models Win on Mobile NPUs](https://utraai.com/posts/how-diffusion-large-language-models-win-on-mobile-npus/)

## License & Attribution

Published under **CC-BY 4.0**. Free to use in benchmarks, papers, dashboards, and tutorials with link attribution to [Utraai](https://utraai.com/rankings/ai-models/).
