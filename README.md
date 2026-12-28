# Utraai — Live AI Model Pricing, VRAM & Benchmark Dataset

[![AI Models Tracked](https://utraai.com/badges/ai-models-count.svg)](https://utraai.com/rankings/ai-models/)
[![LLM Cost Calculator](https://utraai.com/badges/llm-cost-calculator.svg)](https://utraai.com/tools/llm-cost-calculator/)
[![Local LLM VRAM Calculator](https://utraai.com/badges/vram-calculator.svg)](https://utraai.com/tools/vram-calculator/)

Auto-updated weekly dataset of frontier and open-weights LLM pricing, context windows, and normalized task benchmarks maintained by [Utraai](https://utraai.com/).

- **Last Updated:** 2026-12-28
- **Models Tracked:** 36
- **Interactive Rankings:** [https://utraai.com/rankings/ai-models/](https://utraai.com/rankings/ai-models/)
- **LLM API Cost Calculator:** [https://utraai.com/tools/llm-cost-calculator/](https://utraai.com/tools/llm-cost-calculator/)
- **Local LLM VRAM & GPU Calculator:** [https://utraai.com/tools/vram-calculator/](https://utraai.com/tools/vram-calculator/)
- **Live No-Auth JSON API:** [https://utraai.com/api/v1/models.json](https://utraai.com/api/v1/models.json)

## Top 15 Models by Composite Intelligence Score

| Rank | Model | Provider | Score | Input $/1M | Output $/1M | Blended $/1M | Context | Open Weights |
| ---: | --- | --- | ---: | ---: | ---: | ---: | ---: | :---: |
| 1 | **Claude Opus 5.6** | Anthropic | 98/100 | $4.00 | $20.00 | $8.00 | 1000K | No |
| 2 | **Claude Fable 5.2** | Anthropic | 95/100 | $8.00 | $40.00 | $16.00 | 1000K | No |
| 3 | **GPT-6.3 Astra** | OpenAI | 94/100 | $8.00 | $40.00 | $16.00 | 1050K | No |
| 4 | **Claude Sonnet 5.6** | Anthropic | 92/100 | $2.00 | $10.00 | $4.00 | 1000K | No |
| 5 | **Gemini 4 Neon** | Google | 92/100 | $3.00 | $15.00 | $6.00 | 1049K | No |
| 6 | **Gemini Helium** | Google | 88/100 | $1.50 | $7.50 | $3.00 | 1049K | No |
| 7 | **Gemini 4 Carbon** | Google | 88/100 | $4.00 | $20.00 | $8.00 | 1049K | No |
| 8 | **Claude Opus 5.5** | Anthropic | 88/100 | $4.00 | $20.00 | $8.00 | 1000K | No |
| 9 | **GPT-6.2 Sol** | OpenAI | 88/100 | $2.00 | $10.00 | $4.00 | 1050K | No |
| 10 | **Claude Sonnet 5.5** | Anthropic | 86/100 | $2.00 | $10.00 | $4.00 | 1000K | No |
| 11 | **Gemini 4 Hydrogen** | Google | 85/100 | $1.50 | $7.50 | $3.00 | 1049K | No |
| 12 | **GPT-6.1 Terra** | OpenAI | 81/100 | $1.00 | $5.00 | $2.00 | 1050K | No |
| 13 | **Kimi K3.2 Flash** | Moonshot AI | 78/100 | $0.30 | $1.20 | $0.52 | 1049K | No |
| 14 | **Kimi K3.1 Pro** | Moonshot AI | 77/100 | $0.30 | $8.00 | $2.23 | 1049K | Yes |
| 15 | **MiniMax M4** | MiniMax | 77/100 | $0.80 | $3.10 | $1.38 | 1049K | No |

## Files in This Repository

- `data/ai-models.json` — Full structured JSON dataset
- `data/ai-models.csv` — Flat CSV table ready for pandas, DuckDB, or Google Sheets

## Methodology

Pricing, context windows, and release dates sync automatically from the live OpenRouter public catalog. Scores normalize real Artificial Analysis (Intelligence, Engineering, Strategy & Ops, Finance) and Design Arena ELO benchmarks alongside 3:1 blended API cost.

## Deep-Dive Technical Guides

- [Lyria 4 Redefines Generative AI in Music Production](https://utraai.com/posts/lyria-4-redefines-generative-ai-in-music-production/)
- [Deterministic State Machines AI Agent Orchestration](https://utraai.com/posts/deterministic-state-machines-ai-agent-orchestration/)
- [Scaling LLM Inference on Budget Hardware with MCAP](https://utraai.com/posts/scaling-llm-inference-on-budget-hardware-with-mcap/)
- [Scaling Predictive Maintenance with Semi-Supervised Learning](https://utraai.com/posts/scaling-predictive-maintenance-with-semi-supervised-learning/)
- [Quantile Regression: Beyond the Average: Solving AI](https://utraai.com/posts/beyond-the-average-solving-ai-transparency-with-optimal/)
- [Fixing Drift in Autoregressive Forecasting with Neural](https://utraai.com/posts/fixing-drift-in-autoregressive-forecasting-with-neural/)

## License & Attribution

Published under **CC-BY 4.0**. Free to use in benchmarks, papers, dashboards, and tutorials with link attribution to [Utraai](https://utraai.com/rankings/ai-models/).
