# Hi, I'm Sealkeeper 👋

**AI Infrastructure · Solana On-Chain Security & Data Systems · Production Self-Hosting**

I ship fast, zero-bloat, production-verified software across **Solana DeFi risk engineering**, **MCP/Agent automation**, and **turnkey self-hosted AI stacks** (`Dify`, `n8n`, `Ollama/RAGFlow`, `Postiz`, `Caddy HTTPS`).

---

## ⚡ Featured Live Production Apps (Solana × CoinGecko Onchain API)

All 4 standalone applications run live in the browser with **real-time CoinGecko Onchain API** + **live Solana Mainnet-Beta JSON-RPC** (`getAccountInfo` SPL Mint/Freeze audits, live slot/TPS, zero fabricated numbers) and green GitHub Actions CI:

| Product | Track / Domain | Core Capability | Live App & Repo |
|---|---|---|---|
| **DeltaPulse** | Solana Perps & pm-AMM | Live Solana Devnet Paradigm `pm-AMM` (`GV1F…N16y`) terminal: Black-Scholes digital Greeks, exact Perp Delta-Hedge + Liquidation Shield, multi-outcome GroupMarket coherence arb & 3-venue oracle resolver (8/8 Vitest CI) | [Live App](https://sealkeeper.github.io/deltapulse-solana-pmamm/) · [Demo](https://sealkeeper.github.io/deltapulse-solana-pmamm/demo.html) · [Repo](https://github.com/Sealkeeper/deltapulse-solana-pmamm) |
| **TailGuard AI** | Trading & Financial Markets | 7-factor continuous rug-risk firewall, live 24h OHLCV volatility, Phantom wallet, hard Jupiter swap lock & 5-tool zero-dep MCP server | [Live App](https://sealkeeper.github.io/tailguard-solana-agent/) · [Repo](https://github.com/Sealkeeper/tailguard-solana-agent) |
| **SolCheck** | Consumer Apps | Web2 FDA-style **Token Nutrition Label** (`A–F` grade), `$50–$10K` exit cash-out slippage simulator, 1-click wallet health checkup & PNG card export | [Live App](https://sealkeeper.github.io/solcheck-solana-label/) · [Repo](https://github.com/Sealkeeper/solcheck-solana-label) |
| **RugClock Atlas** | Analytics, Data & Media | Live data journalism comparing `/new_pools` vs `/trending_pools`: Liquidity Survival Multiple (~110×–127×), Wash-Trading scatter, Lorenz/Gini curve & 1200×675 infographic PNG export | [Live App](https://sealkeeper.github.io/rugclock-solana-atlas/) · [Repo](https://github.com/Sealkeeper/rugclock-solana-atlas) |
| **GeckoSentinel** | AI Agents | Autonomous 30s **Observe → Verify → Decide → Act → Audit** Solana watchtower with `$10K` paper vault, auto SL/TP, grounded Q&A receipts & 24/7 headless webhook daemon | [Live App](https://sealkeeper.github.io/geckosentinel-solana-agent/) · [Repo](https://github.com/Sealkeeper/geckosentinel-solana-agent) |
| **SentinelRail** | Gno.land (GnoVM v1.8.1) | Policy-enforced on-chain `ugnot` AI-agent treasury vaults: 6-axis guardrails, two-tier Owner Co-Sign queue, zero-dust multi-recipient splits & 1-click kill switch (12/12 GnoVM CI) | [Live Cockpit](https://sealkeeper.github.io/sentinelrail-gno/) · [Repo](https://github.com/Sealkeeper/sentinelrail-gno) |

---

## 🛠️ Self-Hosted AI Ops & Automation Kits

- **Open-Source Starter Templates**: [`Sealkeeper/self-hosted-ai-ops-templates`](https://github.com/Sealkeeper/self-hosted-ai-ops-templates) — Battle-tested `docker-compose` & `Caddy` auto-HTTPS baselines for `Dify`, `n8n`, and `Postiz`.
- **Production All-in-One Bundle (`$29`)**: [AI Ops & MCP Production Kit](https://sealkeeper.github.io/interactive-lab-studio/overseas_kit.html) — Full hardened Docker Compose stacks + Caddy TLS + zero-dep Webhook Relay Bot + 5-tool Solana MCP Server + Ollama/RAGFlow GPU/CPU playbooks.
- **Interactive Automation & Deployment Studio (中文演示厅)**: [Interactive Lab & AI Ops Studio](https://sealkeeper.github.io/interactive-lab-studio/ai_automation_demo.html) — Live Feishu multi-group keyword relay simulator, Dify/Ollama VRAM estimator & AI-coded web app HTTPS deployment calculator.

---

## 🧰 Core Stack

- **Languages & Runtime**: TypeScript / JavaScript (Node.js 22+ zero-dep ESM), Python 3.12, Bash / PowerShell
- **Web3 & Data**: Solana JSON-RPC (`@solana/web3.js` / raw SPL `jsonParsed`), CoinGecko Onchain API, Jupiter Swap Routing, MCP (Model Context Protocol)
- **Infra & Self-Hosting**: Docker Compose, Caddy (automatic Let's Encrypt TLS), Nginx, PostgreSQL / pgvector, Redis, GitHub Actions CI/CD, Dify, n8n, Ollama, RAGFlow
