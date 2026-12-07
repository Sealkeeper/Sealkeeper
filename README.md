# Hi, I'm Sealkeeper (Rui Jie) 👋

**Solana & Nervos L2 Protocol Engineering · AI Agent Infrastructure · Native Mobile & MCP Systems**

I ship zero-bloat, production-verified software across **Solana DeFi & Mobile (`pm-AMM`, MWA 2.0, CoinGecko)**, **Nervos Fiber L402 micro-payments**, **Gno.land on-chain policy vaults**, **Model Context Protocol (MCP) servers**, and **self-hosted AI Ops (`Dify`, `n8n`, `Ollama/RAGFlow`, `Caddy HTTPS`)**.

---

## ⚡ Featured Flagship Projects (Dec 2026 Live Deployments)

| Project | Ecosystem / Track | Key Engineering & Verified Proof | Live App & Repo |
|---|---|---|---|
| **DeltaPulse** | **Solana Foundation** Perps & Prediction Markets | Perp-hedged Paradigm `pm-AMM` terminal (`GV1F…N16y`), interactive Hedge Stress-Test Simulator + JSON/CSV audit export, 3-venue oracle quorum resolver & **4 finalized Devnet swaps/LP builder txs** | [Live App](https://sealkeeper.github.io/deltapulse-solana-pmamm/) · [Repo](https://github.com/Sealkeeper/deltapulse-solana-pmamm) |
| **SeekerPulse** | **Solana Mobile Seeker** × CoinGecko (`Long Tail`) | **100% Native Kotlin + Jetpack Compose** Android Token Risk Radar & SPL Mint/Freeze Auditor with real **MWA 2.0.3** (`FakeWallet v2.2.1` KVM CI verified) & zero hardcoded keys | [Showcase & Demo](https://sealkeeper.github.io/seekerpulse-android/) · [APK v1.0](https://github.com/Sealkeeper/seekerpulse-android/releases/download/v1.0.0/seekerpulse-v1.0.apk) · [Repo](https://github.com/Sealkeeper/seekerpulse-android) |
| **FiberTap** | **Nervos CKB Fiber** (`v0.10.1`) | Zero-subscription HTTP-402 / L402 sub-cent (`0.02–0.05 CKB`) Pay-Per-Prompt Studio, 30s Creator Paywall Builder, HMAC Macaroon + `HTTP 409` anti-replay (`9/9` CI pass) | [Live Studio](https://sealkeeper.github.io/fibertap-ckb-l402/) · [Demo](https://sealkeeper.github.io/fibertap-ckb-l402/demo.html) · [Repo](https://github.com/Sealkeeper/fibertap-ckb-l402) |
| **SentinelRail** | **Gno.land** (`onyx-1`, GnoVM `v1.8.1`) | Policy-enforced on-chain `ugnot` AI-agent treasury realm (`p/` + `r/` deployed live on Onyx-1): 6-axis guardrails, two-tier Owner Co-Sign queue & kill switch (`12/12` GnoVM CI) | [Live Cockpit](https://sealkeeper.github.io/sentinelrail-gno/) · [Repo](https://github.com/Sealkeeper/sentinelrail-gno) |
| **TailGuard AI** | **Solana × CoinGecko** (`Trading & Financial Markets`) | 7-factor continuous rug-risk firewall, live 24h OHLCV volatility, Phantom wallet, hard Jupiter swap lock & 5-tool zero-dep MCP server | [Live App](https://sealkeeper.github.io/tailguard-solana-agent/) · [Repo](https://github.com/Sealkeeper/tailguard-solana-agent) |
| **SolCheck** | **Solana × CoinGecko** (`Consumer Apps`) | FDA-style **Token Nutrition Label** (`A–F` grade), `$50–$10K` exit slippage simulator, 1-click wallet checkup & PNG card export | [Live App](https://sealkeeper.github.io/solcheck-solana-label/) · [Repo](https://github.com/Sealkeeper/solcheck-solana-label) |
| **RugClock Atlas** | **Solana × CoinGecko** (`Analytics, Data & Media`) | Live data journalism comparing `/new_pools` vs `/trending_pools`: Survival Multiple, Wash-Trading scatter, Lorenz/Gini curve & 1200×675 PNG export | [Live App](https://sealkeeper.github.io/rugclock-solana-atlas/) · [Repo](https://github.com/Sealkeeper/rugclock-solana-atlas) |
| **GeckoSentinel** | **Solana × CoinGecko** (`AI Agents`) | Autonomous 30s **Observe → Verify → Decide → Act → Audit** Solana watchtower with `$10K` paper vault, auto SL/TP & grounded Q&A | [Live App](https://sealkeeper.github.io/geckosentinel-solana-agent/) · [Repo](https://github.com/Sealkeeper/geckosentinel-solana-agent) |

---

## 🔌 MCP Servers, AI Ops & Developer Kits

- **Solana Intel MCP Actor**: [`Sealkeeper/solana-intel-mcp-actor`](https://github.com/Sealkeeper/solana-intel-mcp-actor) — Zero-dependency Node.js 22 Streamable HTTP (`/mcp`, `/sse`) + Batch Dataset MCP server for Solana rug-risk firewalling & perp-vs-binary hedge telemetry (CI verified `10/10`).
- **Open-Source Self-Hosting Baselines**: [`Sealkeeper/self-hosted-ai-ops-templates`](https://github.com/Sealkeeper/self-hosted-ai-ops-templates) — Hardened `docker-compose` & `Caddy` auto-HTTPS baselines for `Dify`, `n8n`, and `Postiz`.
- **AI Ops & MCP Production Kit (`$49` Core / `$149` Pro)**: [Landing Page & Specs](https://sealkeeper.github.io/interactive-lab-studio/overseas_kit.html) — Turnkey Compose stacks, TLS automation, zero-dep Webhook Relay Bot & 5-tool Solana MCP Server.
- **Interactive Automation Studio (中文演示厅)**: [Interactive Lab & AI Ops Studio](https://sealkeeper.github.io/interactive-lab-studio/ai_automation_demo.html) — Feishu multi-group relay simulator, Dify/Ollama VRAM estimator & HTTPS deployment calculator.

---

## 🧰 Core Stack

- **Languages & Mobile**: TypeScript / Node.js 22 (zero-dep ESM), Kotlin + Jetpack Compose (Android / Solana MWA 2.0), Gno (`GnoVM v1.8.1`), Python 3.12, Solidity / Foundry
- **Web3 & Protocols**: Solana (`@solana/web3.js`, `@pm-amm/sdk`, SPL `jsonParsed`, Mobile Wallet Adapter), Nervos Fiber (`v0.10.1` HTTP-402 / L402), CoinGecko Onchain API, MCP (`Streamable HTTP`)
- **Infra & CI/CD**: Docker Compose, Caddy (automatic TLS), GitHub Actions (including KVM Android emulator CI), Playwright E2E, Vitest
