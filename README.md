### Menger Wen (Jie Wen / 文杰)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

Quantitative systems, market microstructure & AI engineering — CUHK-Shenzhen Financial Engineering ’28 · UC Berkeley Fall 2025.

I build high-throughput quantitative research systems in C++ and Python, study empirical asset pricing and language-model interpretability, and ship local-first AI and web tools I use every day. Currently on a gap year in Shanghai for full-time China A-share Level-2 microstructure research.

**[Website](https://mengerwen.github.io)** · **[Interactive L2 Case Study](https://mengerwen.github.io/l2-window/)** · **[X (@MengerWen)](https://x.com/MengerWen)** · **[LinkedIn](https://www.linkedin.com/in/wen-jie)** · **[Email](mailto:mengerwenjie@gmail.com)**

---

#### Selected Work *(reverse chronological)*

| Period | Project | Highlights | Stack |
| :--- | :--- | :--- | :--- |
| `2026-06–Present` | **[sirui-quant-research](https://github.com/MengerWen/sirui-quant-research)** *(Flagship)* · [Interactive Replay](https://mengerwen.github.io/l2-window/) | Native C++ Apache Doris binary streaming gateway & exchange-rule-verified SZSE/SSE Level-2 order-book replay (601 trading days / ~1.72M SZSE stock-days), 328–344 cross-sectional `09:30–09:35` behavioral factors, two-pass frozen calibration, 15-fold causal LightGBM, and 5,596 passing regression tests. | `C++` `Python` `LightGBM` `Doris` |
| `2026-10–Present` | **Local-First AI Workflows** *(Private)* | Daily-use personal knowledge & AI-agent tooling: Cloudflare Workers, D1, and R2 for low-latency sync/storage, MCP servers for tool access, local Whisper transcription, and Playwright E2E verification. | `Cloudflare` `MCP` `Whisper` `Playwright` |
| `2026-06–2026-10` | **[online-budget-ledger](https://github.com/MengerWen/online-budget-ledger)** · [Live PWA](https://online-budget-ledger.vercel.app) | Online-first personal finance & parallel multi-tier budget tracker enforcing per-user Postgres Row Level Security (`auth.uid() = user_id`), lunar/Gregorian analytics, JSON merge import, and Vitest suite. | `React` `TypeScript` `Vite` `Supabase` |
| `2026-07` | **[nb2md](https://github.com/MengerWen/nb2md)** | Lossless Jupyter Notebook (`.ipynb`) to Markdown CLI preserving code, outputs, tracebacks, images, HTML tables, JSON, LaTeX, and attachments for docs & LLM context pipelines. | `Python` `CLI` `Jupyter` |
| `2026-03–2026-04` | **[Delta-Neutral Perpetual Funding-Rate Arbitrage](https://github.com/MengerWen/Deep-Learning-Based-Delta-Neutral-Statistical-Arbitrage-on-Perpetual-Funding-Rates)** | Hybrid quant & DeFi prototype pairing off-chain ML/sequence-model funding-rate signals and cost-aware backtesting with an on-chain Solidity vault and demo UI. | `Python` `PyTorch` `Solidity` |

---

#### Research

- **`2026-01–2026-05` · [Graph-Enhanced Conditional Latent Factor Pricing](https://github.com/MengerWen/MFE5340-AI-in-Financial-Engineering/tree/main/Final%20Project)** *(CUHK-Shenzhen, supervised by Prof. Chuan Shi)* — Look-ahead-bias-controlled China A-share monthly panel (90,351 stock-months, 218 features, 1,678 CSI 500 stocks across 211 months). Dynamic similarity-hybrid GCN outperformed the characteristic-only Conditional Autoencoder in rank IC (`0.0374` vs. `−0.0008`), beat static industry-only and frozen test-graph ablations, and led all baselines in long-only value-weighted Sharpe (`1.18` at `10` bps), while IPCA remained stronger on raw OOS R² and long-short Sharpe.
- **`2025-08–2025-12` · [The Impact of Polysemanticity on the Locality of Neuron-level vs. Layer-level Model Editing](https://mengerwen.github.io/papers/cs182-polysemanticity-model-editing.pdf)** *(UC Berkeley CS 182, Lead Implementer, published as Jie Wen; PDF)* — 100-pair factual editing benchmark and neuron-level FiNE vs. mixed-precision rank-one ROME on `Pythia-6.9B`. Showed neuron-level control is not automatically more local than layer-level edits (`88.5%` collateral drop under FiNE in high-overlap pairs and `77.2%` even in low-overlap controls; `65.8%` vs. `21.0%` under ROME, `p = 3.3 × 10⁻⁵`), with cross-scale overlap rank consistency across Pythia `70M–1B` (`r ≥ 0.75`).

---

#### Core Stack

- **Systems & Data**: C++, Python, SQL (Apache Doris / PostgreSQL), high-throughput tick streaming & order-book replay
- **ML & Empirical Research**: PyTorch, LightGBM, graph neural networks, LLM mechanistic interpretability, causal evaluation
- **Web & AI Tooling**: TypeScript, React, Vite, Cloudflare Workers / D1 / R2, Supabase, MCP, Playwright
