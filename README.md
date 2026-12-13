# Hi, I'm Sealkeeper (Rui Jie) 👋

**Web3 Protocol & Security Engineering · Autonomous AI Agents · MCP Servers · Native Mobile · Self-Hosted AI Ops**

I ship zero-bloat, production-verified software with public CI, live deployments, and on-chain receipts across **Gno.land policy realms**, **Solana DeFi & Mobile (`pm-AMM`, MWA 2.0.3, CoinGecko)**, **Nervos Fiber L402 micro-payments**, **Model Context Protocol (MCP) servers**, and **self-hosted Multi-Agent / Dify / RAG / Docker AI Ops**.

---

## ⚡ Flagship Live Deliveries (Dec 2026 · Verified On-Chain & CI Green)

| Project | Ecosystem / Track | Verified Engineering & On-Chain Proof | Live App, Video & Source |
|---|---|---|---|
| **SentinelRail v2** | **Gno.land** (`onyx-1`, GnoVM `v1.8.1`) | Security-hardened AI-agent `ugnot` treasury (`p/` + `r/sentinelrail_v2`): **12 finalized true dual-key (`Owner != Agent`) adversarial & governance TXs** (blocks `REJECT_ALLOWLIST` prompt-injection & `ErrNotOwner` escalation), **36/36 GnoVM unit tests** (zero pointer escape, epoch-safe veto, Markdown/`txlink` sanitization), **4-tool zero-dep Node 22 Stdio MCP** (`sentinelrail-mcp`), **Adena Wallet** 1-click co-sign & mainnet deploy script | [Live Cockpit](https://sealkeeper.github.io/sentinelrail-gno/) · [114s Demo](https://sealkeeper.github.io/sentinelrail-gno/demo.html) · [12-TX Receipts](https://github.com/Sealkeeper/sentinelrail-gno/blob/main/RECEIPTS.md) · [Repo](https://github.com/Sealkeeper/sentinelrail-gno) |
| **DeltaPulse** | **Solana Foundation** Perps & Prediction Markets | Perp-hedged Paradigm `pm-AMM` terminal (`GV1F…N16y`) with **7 finalized Devnet protocol TXs** (3 Hedge Swaps, 1 LP Deposit, 1 Crowd Vault Init, 2 YES/NO Commits), **3-venue oracle quorum (`<50 bps`)**, interactive Hedge Stress-Test Simulator (`±5%/±15%/±30%` + JSON/CSV judge audit export) & **10/10 Vitest invariant tests** | [Live App](https://sealkeeper.github.io/deltapulse-solana-pmamm/) · [65s Demo](https://sealkeeper.github.io/deltapulse-solana-pmamm/demo.html) · [94s Tech](https://sealkeeper.github.io/deltapulse-solana-pmamm/tech-walkthrough.html) · [Repo](https://github.com/Sealkeeper/deltapulse-solana-pmamm) |
| **SeekerPulse** | **Solana Mobile Seeker** × CoinGecko (`Long Tail`) | **100% Native Android Kotlin + Jetpack Compose + Material 3** Token Risk Radar & live Solana RPC SPL Mint/Freeze Auditor with real **Solana MWA 2.0.3** (`FakeWallet` Android 34 KVM CI verified), zero WebView & zero hardcoded API keys | [Showcase](https://sealkeeper.github.io/seekerpulse-android/) · [73s Demo](https://sealkeeper.github.io/seekerpulse-android/SeekerPulse_Solana_Mobile_Demo.mp4) · [APK v1.0](https://github.com/Sealkeeper/seekerpulse-android/releases/download/v1.0.0/seekerpulse-v1.0.apk) · [Repo](https://github.com/Sealkeeper/seekerpulse-android) |
| **FiberTap** | **Nervos CKB Fiber** (`v0.10.1`) | Zero-subscription **HTTP-402 / L402** sub-cent (`0.02–0.05 CKB`) Pay-Per-Prompt AI/API billing gateway: Node 22 native HMAC-SHA256 Macaroon + `sha256(preimage)` verification, `HTTP 409` anti-replay table (**9/9 CI pass**) & dual-node Pudge Docker Compose | [Live Studio](https://sealkeeper.github.io/fibertap-ckb-l402/) · [66s Demo](https://sealkeeper.github.io/fibertap-ckb-l402/demo.html) · [Repo](https://github.com/Sealkeeper/fibertap-ckb-l402) |
| **TailGuard AI** | **Solana × CoinGecko** (`Trading & Financial Markets`) | 7-factor continuous rug-risk firewall, live 24h OHLCV realized volatility, SPL Mint/Freeze RPC check, Phantom wallet, hard Jupiter swap lock & **5-tool zero-dep Stdio MCP server** | [Live App](https://sealkeeper.github.io/tailguard-solana-agent/) · [Demo](https://sealkeeper.github.io/tailguard-solana-agent/demo.html) · [Repo](https://github.com/Sealkeeper/tailguard-solana-agent) |
| **SolCheck** | **Solana × CoinGecko** (`Consumer Apps`) | FDA-style **Token Nutrition Label** (`A–F` grade), `$50–$10K` cash-out slippage simulator, 1-click wallet health checkup & shareable PNG card export | [Live App](https://sealkeeper.github.io/solcheck-solana-label/) · [Demo](https://sealkeeper.github.io/solcheck-solana-label/demo.html) · [Repo](https://github.com/Sealkeeper/solcheck-solana-label) |
| **RugClock Atlas** | **Solana × CoinGecko** (`Analytics, Data & Media`) | Live data journalism comparing `/new_pools` vs `/trending_pools`: Liquidity Survival Multiple, Wash-Trading log-log scatter, Lorenz/Gini curve & 1200×675 PNG export | [Live App](https://sealkeeper.github.io/rugclock-solana-atlas/) · [Demo](https://sealkeeper.github.io/rugclock-solana-atlas/demo.html) · [Repo](https://github.com/Sealkeeper/rugclock-solana-atlas) |
| **GeckoSentinel** | **Solana × CoinGecko** (`AI Agents`) | Autonomous 30s **Observe → Verify → Decide → Act → Audit** Solana watchtower with `$10K` paper vault, auto `-10%/+22%` SL/TP, zero-hallucination grounded Q&A & Feishu/Discord/Slack Webhook alerts | [Live App](https://sealkeeper.github.io/geckosentinel-solana-agent/) · [Demo](https://sealkeeper.github.io/geckosentinel-solana-agent/demo.html) · [Repo](https://github.com/Sealkeeper/geckosentinel-solana-agent) |

---

## 🔌 MCP Servers, Multi-Agent & Self-Hosted AI Ops Delivery Kits

- **Solana Intel MCP Actor**: [`Sealkeeper/solana-intel-mcp-actor`](https://github.com/Sealkeeper/solana-intel-mcp-actor) — Zero-dependency Node.js 22 **Streamable HTTP (`/mcp`) + SSE (`/sse`)** & Batch Dataset MCP server exposing 4 live Solana risk, SPL authority & perp-vs-binary hedge tools (**10/10 CI verified**).
- **Self-Hosted AI Ops Templates**: [`Sealkeeper/self-hosted-ai-ops-templates`](https://github.com/Sealkeeper/self-hosted-ai-ops-templates) — Hardened `Docker Compose` + `Caddy` auto-HTTPS baselines for **Dify**, **RAG / Ollama**, **n8n**, **Postiz**, and **AI Vibe-Code Auto-HTTPS deployment**.
- **B2B Engineering Showcase & AI Ops Studio (中文交付展示厅)**: [Interactive Engineering Showcase](https://sealkeeper.github.io/interactive-lab-studio/) · [AI Ops & Feishu Relay Studio](https://sealkeeper.github.io/interactive-lab-studio/ai_automation_demo.html) — Multi-Agent / Dify / RAGFlow / Ollama / Docker / Feishu multi-group webhook relay demos & milestone-based remote engineering.
- **Global AI Ops & MCP Production Kit (`$49` Core / `$149` Pro)**: [Landing Page & Specs](https://sealkeeper.github.io/interactive-lab-studio/overseas_kit.html) — Turnkey Docker Compose stacks, automatic Let's Encrypt TLS, HMAC-SHA256 Webhook Relay & 5-tool zero-dep MCP Server.

---

## 🧰 Core Stack & Verification Standards

- **Languages & Mobile**: TypeScript / Node.js 22 (zero-dep ESM), Python 3.12, Kotlin + Jetpack Compose (Android / Solana MWA 2.0.3), Gno (`GnoVM v1.8.1`), Solidity / Foundry
- **AI Agent & Backend Systems**: Multi-Agent Loops, MCP (`Stdio` & `Streamable HTTP` JSON-RPC 2.0), Dify / RAGFlow / Ollama Private RAG, n8n, Feishu / Discord Signed Webhooks
- **Web3 & Protocols**: Solana (`@solana/web3.js`, `@pm-amm/sdk`, SPL `jsonParsed`, MWA 2.0), Gno.land (`gnokey`, Adena `DoContract`), Nervos Fiber (`v0.10.1` HTTP-402 / L402), CoinGecko Onchain API
- **Infra & QA**: Docker Compose, Caddy Automatic HTTPS, GitHub Actions CI (including Android 34 KVM Emulator CI), Playwright E2E (Desktop + Mobile), Vitest
