<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-LLM-Gateway-API-Observability">
  <img src="assets/banner.svg" alt="Awesome LLM Gateway & Observability Banner" width="100%" />
</a>

# ⚡ Awesome LLM Gateway & API Observability 🔍

**A curated index of production-ready LLM Gateways, Unified Multi-Provider API Proxies, Dynamic Model Routers, Semantic Caches, and OpenTelemetry GenAI Observability Platforms.**

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-LLM-Gateway-API-Observability/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-LLM-Gateway-API-Observability?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-LLM-Gateway-API-Observability/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-LLM-Gateway-API-Observability?style=social" alt="GitHub Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-LLM-Gateway-API-Observability/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-LLM-Gateway-API-Observability?color=blue" alt="Open Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-LLM-Gateway-API-Observability/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

<p align="center">
  🌟 Star this repository if you find it helpful! 🌟 • 🤝 PRs & contributions welcome!
</p>

</div>

---

> **SEO & Keywords**: LLM Gateway, AI Gateway, LLM Observability, Model Context Protocol (MCP), Dynamic LLM Routing, OpenTelemetry, GenAI Tracing, Semantic Caching, LiteLLM, Langfuse, Portkey, Envoy Gateway, APISIX, Kong AI, Helicone, Promptfoo, LLMOps, Cost Management, Model Load Balancing.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source Equivalents & Tools](#️-open-source-equivalents--tools)
  - [🌐 Unified LLM Gateways & Multi-Provider API Proxies](#-unified-llm-gateways--multi-provider-api-proxies)
  - [⚡ High-Performance Rust, Go & C++ AI Gateways](#-high-performance-rust-go--c-ai-gateways)
  - [📈 Self-Hosted LLM Observability, Tracing & Evaluation Platforms](#-self-hosted-llm-observability-tracing--evaluation-platforms)
  - [🧠 Dynamic Model Routers, Load Balancers & Semantic Caches](#-dynamic-model-routers-load-balancers--semantic-caches)
  - [🛡️ OpenTelemetry GenAI Instrumentation, Guardrails & Security Middleware](#️-opentelemetry-genai-instrumentation-guardrails--security-middleware)
- [📈 Star History](#-star-history)
- [🤝 Contributing](#-contributing)
- [💖 Support & Sponsorship](#-support--sponsorship)

---
## 📊 Sector Overview & Market Dynamics

The LLM Gateway and AI Observability sector is experiencing rapid expansion, growing from an estimated ~$2 billion in 2024–2025 toward a projected $10+ billion market by the early 2030s (~25–35% CAGR) as enterprises shift GenAI workloads from experimentation into production. The sector is currently transitioning from a moderately fragmented developer-tool landscape into an aggressively consolidating market where specialized point-solutions are increasingly absorbed by enterprise cloud/edge networks (e.g., Cloudflare), APM incumbents (e.g., Datadog), and major data platforms (e.g., ClickHouse acquiring Langfuse, Palo Alto Networks acquiring Portkey).

---

## 🏢 SaaS/Hosted Platforms

Commercial, cloud-hosted AI gateways, unified model routing APIs, managed proxy control planes, and enterprise LLM observability platforms.

| Product | Company Scale / Valuation / Revenue | Starting Paid Price | Free Tier Limits / Free Trial | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare AI Gateway](https://cloudflare.com)** | **$100B+ Market Cap** (~$2.96B ARR) | **$5/mo** (Workers Paid plan for higher log volume & retention) | **100,000 logs stored** across gateways, 10 gateways/acct, up to 25 MB/request; core proxying & caching are free forever | Managed edge proxy sitting between applications and AI providers for unified analytics, response caching, rate limiting, and fallback routing. |
| **[Langfuse Cloud](https://langfuse.com)** | **Acquired by ClickHouse** (~$15B ClickHouse valuation; $4.5M seed raised) | **$29/mo** (Core tier, billed monthly; $8 per 100k extra units) | **50,000 units/mo free forever**, max 2 users, 30-day data retention, 1,000 requests/min ingestion cap | Hosted enterprise LLM engineering and observability platform offering deep trace trees, prompt versioning, evaluations, and cost attribution. |
| **[OpenRouter](https://openrouter.ai)** | **$1.3B Valuation** ($113M Series B raised) | **Pay-as-you-go** (~5.5% platform margin on model tokens) | **50 requests/day** for free-model variants (`:free`) at 20 RPM (scales to 1,000 requests/day after $10 lifetime credit purchase) | Commercial unified API gateway providing instant access to hundreds of LLMs across providers with automated fallbacks, rate-limit pooling, and usage analytics. |
| **[Martian](https://withmartian.com)** | **~$1.3B Valuation** (~$18M–$32M raised) | **Usage-based / $19/mo** (starts with usage routing fees + model costs) | **No public permanent free plan**; developer access granted via custom test credits or demo onboarding upon dashboard registration | Dynamic commercial LLM router inspecting prompt complexity in real time to route requests to the highest-performing, lowest-cost model. |
| **[Portkey](https://portkey.ai)** | **Acquired by Palo Alto Networks** (~$100M–$250M pre-acquisition valuation; $18M raised) | **$49/mo** (Pro tier, billed monthly) | **10,000 requests/mo free forever**, basic gateway routing, logging, and observability | Enterprise AI gateway and observability platform featuring unified API routing, semantic caching, guardrails, virtual keys, and spend tracking. |
| **[TrueFoundry AI Gateway](https://truefoundry.com)** | **~$21.3M Raised** (Series A led by Intel Capital) | **$25/user/mo** (Pro tier packages start ~$499/mo) | **50,000 requests/mo free forever**, up to 3 users, 5 model accounts, 7-day log retention | Enterprise ML/LLM deployment and AI gateway platform featuring unified model access, RBAC governance, rate limiting, and audit logs. |
| **[Helicone Cloud](https://helicone.ai)** | **$25M Valuation** ($5M Seed round raised) | **$79/mo** (Pro tier, billed monthly) | **10,000 requests/mo free forever**, 1 GB storage, 1-month retention, 1 seat | Managed LLM observability and proxy service capturing request logs, token costs, latency, caching, and user analytics via a one-line header change. |
| **[Keywords AI](https://keywordsai.co)** | **Seed-stage / YC W24** (Venture-backed) | **$199/mo** (Team plan, billed annually; $249 billed monthly) | **100,000 logs/spans free forever**, 1,000 eval scores, 30-day retention, ~4,200 requests/min | Hosted LLM monitoring and unified API gateway built for real-time request logging, prompt management, and multi-provider failover. |
| **[LiteLLM Enterprise / BerriAI Cloud](https://litellm.ai)** | **Seed-stage / YC W23** ($1.6M raised) | **~$30,000/yr** (Enterprise Standard custom license, ~$2,500/mo billed annually) | **Free forever open-source core proxy** (unlimited self-hosted requests/tokens, MIT license, zero proxy fee) | Commercial enterprise control plane and support for LiteLLM Proxy offering SSO, custom SLAs, virtual budget keys, and chargeback reporting. |
| **[Unify.ai](https://unify.ai)** | **Seed-stage** ($8M seed raised on SAFEs) | **~$75/mo** (Team workspace credit plan / pass-through usage) | **Free starter credit pool** (~1,000 test queries/credits for evaluation) | Cloud LLM routing and live benchmarking API that dynamically selects optimal model endpoints based on speed, cost, and quality thresholds. |
---

## 🛠️ Open-Source Equivalents & Tools

Free and open-source software (FOSS) LLM API proxies, ultra-fast Rust/Go gateways, self-hosted observability suites, semantic caches, and OpenTelemetry instrumentation libraries. Sorted by GitHub Stars_Count in descending order.

---

### 🌐 Unified LLM Gateways & Multi-Provider API Proxies

* **[Dify](https://github.com/langgenius/dify)** [![GitHub_Stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers) - Production-grade open-source LLM application platform, workflow orchestrator, and model proxy layer unifying 100+ LLMs with visual prompt pipelines and agent routing.
* **[LiteLLM (BerriAI)](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers) - The premier open-source Python SDK and proxy server translating 100+ LLM APIs into the OpenAI format with virtual keys, spend tracking, and load balancing.
* **[Kong AI Gateway](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers) - Enterprise cloud-native API and AI gateway extended with AI plugins for multi-LLM routing, token rate limiting, prompt decoration, and semantic caching.
* **[One API](https://github.com/songquanpeng/one-api)** [![GitHub_Stars](https://img.shields.io/github/stars/songquanpeng/one-api?style=social&color=white)](https://github.com/songquanpeng/one-api/stargazers) - Popular open-source LLM API management and distribution gateway offering unified OpenAI-compatible endpoints, token billing, and channel balancing.
* **[APISIX AI Gateway (Apache)](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers) - High-performance open-source cloud-native API gateway with native AI proxy, token-based throttling, and multi-provider failover plugins.
* **[Portkey AI Gateway](https://github.com/Portkey-AI/gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/Portkey-AI/gateway?style=social&color=white)](https://github.com/Portkey-AI/gateway/stargazers) - Blazing-fast open-source AI gateway written in TypeScript supporting multi-provider routing, automatic retries, fallbacks, and request logging.
* **[BricksLLM](https://github.com/bricks-cloud/BricksLLM)** [![GitHub_Stars](https://img.shields.io/github/stars/bricks-cloud/BricksLLM?style=social&color=white)](https://github.com/bricks-cloud/BricksLLM/stargazers) - Cloud-native open-source enterprise AI gateway in Go providing OpenAI-compatible routing, fine-grained rate limits, and spend enforcement.

---

### ⚡ High-Performance Rust, Go & C++ AI Gateways

* **[TensorZero](https://github.com/tensorzero/tensorzero)** [![GitHub_Stars](https://img.shields.io/github/stars/tensorzero/tensorzero?style=social&color=white)](https://github.com/tensorzero/tensorzero/stargazers) - High-performance open-source LLMOps platform written in Rust combining an LLM gateway, observability, optimization, and A/B experimentation.
* **[Bifrost (Maxim AI)](https://github.com/maximhq/bifrost)** [![GitHub_Stars](https://img.shields.io/github/stars/maximhq/bifrost?style=social&color=white)](https://github.com/maximhq/bifrost/stargazers) - Ultra-fast open-source Go AI gateway delivering sub-millisecond overhead, semantic caching, MCP support, virtual keys, and unified provider routing.
* **[Envoy AI Gateway](https://github.com/envoyproxy/ai-gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/ai-gateway?style=social&color=white)](https://github.com/envoyproxy/ai-gateway/stargazers) - Open-source Kubernetes-native AI gateway built on Envoy Proxy for scalable LLM traffic routing, token rate limiting, and upstream auth.
* **[KubeAI](https://github.com/kubeai-project/kubeai)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeai-project/kubeai?style=social&color=white)](https://github.com/kubeai-project/kubeai/stargazers) - Open-source Kubernetes-native AI inference operator and OpenAI-compatible gateway featuring scale-from-zero and intelligent routing.
* **[ai-panel](https://github.com/ai-dashboad/ai-panel)** [![GitHub_Stars](https://img.shields.io/github/stars/ai-dashboad/ai-panel?style=social&color=white)](https://github.com/ai-dashboad/ai-panel/stargazers) - MIT-licensed, self-hosted AI API gateway and token relay written in Go and React, with OpenAI and Anthropic compatibility, multi-upstream key pools and automatic failover, RPM/TPM rate limits, and prepaid usage billing.

---

### 📈 Self-Hosted LLM Observability, Tracing & Evaluation Platforms

* **[Langfuse](https://github.com/langfuse/langfuse)** [![GitHub_Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers) - Leading open-source LLM engineering and observability platform providing nested trace visualization, token/cost tracking, prompt management, and evals.
* **[MLflow](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers) - Open-source AI engineering and evaluation platform for agents, LLMs, and models with full tracing, model governance, and cost analytics.
* **[Promptfoo](https://github.com/promptfoo/promptfoo)** [![GitHub_Stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=social&color=white)](https://github.com/promptfoo/promptfoo/stargazers) - CLI and library for testing, red-teaming, evaluating, and pentesting LLM outputs, agents, and multi-model gateway deployments.
* **[Opik (Comet)](https://github.com/comet-ml/opik)** [![GitHub_Stars](https://img.shields.io/github/stars/comet-ml/opik?style=social&color=white)](https://github.com/comet-ml/opik/stargazers) - Open-source end-to-end LLM tracing, debugging, and evaluation platform engineered for high-throughput production trace logging.
* **[DeepEval](https://github.com/confident-ai/deepeval)** [![GitHub_Stars](https://img.shields.io/github/stars/confident-ai/deepeval?style=social&color=white)](https://github.com/confident-ai/deepeval/stargazers) - The production-grade open-source LLM evaluation framework with unit-testing for RAG, hallucination metrics, and response scoring.
* **[Arize Phoenix](https://github.com/Arize-ai/phoenix)** [![GitHub_Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers) - Open-source, OpenTelemetry-native AI observability and evaluation platform capturing LLM spans, retrieval traces, and latency metrics.
* **[Chainlit](https://github.com/Chainlit/chainlit)** [![GitHub_Stars](https://img.shields.io/github/stars/Chainlit/chainlit?style=social&color=white)](https://github.com/Chainlit/chainlit/stargazers) - Open-source conversational AI framework with native chain-of-thought observability, multi-modal routing, and visualization.
* **[Helicone](https://github.com/Helicone/helicone)** [![GitHub_Stars](https://img.shields.io/github/stars/Helicone/helicone?style=social&color=white)](https://github.com/Helicone/helicone/stargazers) - Open-source LLM observability suite and proxy logging prompts, completions, latency, and USD costs with Docker self-hosting.
* **[Langtrace AI](https://github.com/Scale3-Labs/langtrace)** [![GitHub_Stars](https://img.shields.io/github/stars/Scale3-Labs/langtrace?style=social&color=white)](https://github.com/Scale3-Labs/langtrace/stargazers) - Open-source OpenTelemetry-based observability platform tracking API latency, token usage, and traces across LLMs and vector databases.

---

### 🧠 Dynamic Model Routers, Load Balancers & Semantic Caches

* **[vLLM](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers) - High-throughput, memory-efficient distributed LLM serving engine with KV-cache-aware routing, PagedAttention, and OpenAI-compatible API serving.
* **[GPTCache](https://github.com/zilliztech/GPTCache)** [![GitHub_Stars](https://img.shields.io/github/stars/zilliztech/GPTCache?style=social&color=white)](https://github.com/zilliztech/GPTCache/stargazers) - Open-source semantic cache library for storing LLM API responses and reducing duplicate token costs and response latency.
* **[RouteLLM (LMSYS)](https://github.com/lm-sys/RouteLLM)** [![GitHub_Stars](https://img.shields.io/github/stars/lm-sys/RouteLLM?style=social&color=white)](https://github.com/lm-sys/RouteLLM/stargazers) - Open-source framework by LMSYS for training and serving smart LLM routers that dynamically balance cost and response quality.
* **[Semantic Router (Aurelio Labs)](https://github.com/aurelio-labs/semantic-router)** [![GitHub_Stars](https://img.shields.io/github/stars/aurelio-labs/semantic-router?style=social&color=white)](https://github.com/aurelio-labs/semantic-router/stargazers) - Superfast open-source decision-making layer using semantic vector spaces to route API queries deterministically without LLM latency.
* **[Cohere Toolkit](https://github.com/cohere-ai/cohere-toolkit)** [![GitHub_Stars](https://img.shields.io/github/stars/cohere-ai/cohere-toolkit?style=social&color=white)](https://github.com/cohere-ai/cohere-toolkit/stargazers) - Open-source collection of components, multi-step routing agents, and RAG tools for enterprise-grade LLM deployments.

---

### 🛡️ OpenTelemetry GenAI Instrumentation, Guardrails & Security Middleware

* **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) - Vendor-agnostic proxy to receive, process, and export GenAI telemetry data to any monitoring backend.
* **[NeMo Guardrails (NVIDIA)](https://github.com/NVIDIA/NeMo-Guardrails)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails?style=social&color=white)](https://github.com/NVIDIA/NeMo-Guardrails/stargazers) - Open-source toolkit for adding programmable input/output safety rails and policy enforcement directly into LLM gateway pipelines.
* **[OpenLLMetry (Traceloop)](https://github.com/traceloop/openllmetry)** [![GitHub_Stars](https://img.shields.io/github/stars/traceloop/openllmetry?style=social&color=white)](https://github.com/traceloop/openllmetry/stargazers) - Open-source OpenTelemetry extensions providing instant observability into LLM calls, token counts, and latency for Grafana, Jaeger, and Datadog.
* **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub_Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers) - Comprehensive open-source security toolkit for sanitizing prompts, detecting prompt injections, and redacting PII at the API layer.
* **[OpenTelemetry Python](https://github.com/open-telemetry/opentelemetry-python)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-python?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-python/stargazers) - Core OpenTelemetry Python SDK and instrumentation packages for tracing generative AI calls and distributed services.
* **[OpenInference (Arize)](https://github.com/Arize-ai/openinference)** [![GitHub_Stars](https://img.shields.io/github/stars/Arize-ai/openinference?style=social&color=white)](https://github.com/Arize-ai/openinference/stargazers) - Open-source OpenTelemetry semantic conventions and auto-instrumentors for tracing LLM gateways, agents, and RAG pipelines.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-LLM-Gateway-API-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-LLM-Gateway-API-Observability&type=date&legend=top-left)

---

## 🤝 Contributing

Contributions are always welcome! Feel free to open a Pull Request to add more open-source LLM gateways, multi-provider API proxies, observability suites, or OpenTelemetry tools.

1. 🍴 Fork the repository.
2. 🌿 Create a new branch: `git checkout -b feature/new-gateway-tool`
3. ✍️ Add your project under the appropriate category with its Stars_Badge and a concise description.
4. 🚀 Submit a Pull Request.

---

## 💖 Support & Sponsorship

Thank you for exploring and utilizing **Awesome-LLM-Gateway-API-Observability**! 🚀

If this curated repository helps you navigate the rapidly evolving GenAI infrastructure, AI gateway proxy layers, and LLM observability landscape, please consider supporting the project:

- ⭐ **Star the repository** to boost visibility and help more engineers discover it.
- 🍴 **Fork & Share** with colleagues, teams, and your developer networks.
- ☕ **Buy Me a Coffee / Sponsor**: Support ongoing maintenance and curation via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007).

Your support is genuinely appreciated and keeps open-source curation thriving! ❤️
