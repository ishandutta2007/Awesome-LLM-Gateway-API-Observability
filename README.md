# Awesome-LLM-Gateway-API-Observability

# Awesome-LLM-Gateway-API-Observability



Top LLM Gateway API Observability (Opensource) 🌟 Star if you like it! 🌟



A curated list of top LLM gateways, unified multi-provider API proxies, semantic caching & routing layers, API observability platforms, and OpenTelemetry tracing tools—featuring commercial SaaS/Hosted platforms alongside their open-source equivalents.



---



## Table of Contents



- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source Equivalents & Tools](#open-source-equivalents--tools)

  - [Unified LLM Gateways & Multi-Provider API Proxies](#unified-llm-gateways--multi-provider-api-proxies)

  - [High-Performance Rust, Go & C++ AI Gateways](#high-performance-rust-go--c-ai-gateways)

  - [Self-Hosted LLM Observability, Tracing & Monitoring Platforms](#self-hosted-llm-observability-tracing--monitoring-platforms)

  - [Dynamic Model Routers, Load Balancers & Semantic Caches](#dynamic-model-routers-load-balancers--semantic-caches)

  - [OpenTelemetry GenAI Instrumentation & Guardrail Middleware](#opentelemetry-genai-instrumentation--guardrail-middleware)

- [Contributing](#contributing)



---



## Sector Overview & Market Dynamics

The LLM Gateway and AI Observability sector is experiencing rapid expansion, growing from an estimated ~$2 billion in 2024–2025 toward a projected $10+ billion market by the early 2030s (~25–35% CAGR) as enterprises shift GenAI workloads from experimentation into production. The sector is currently transitioning from a moderately fragmented developer-tool landscape into an aggressively consolidating market where specialized point-solutions are increasingly absorbed by enterprise cloud/edge networks (e.g., Cloudflare), APM incumbents (e.g., Datadog), and major data platforms (e.g., ClickHouse acquiring Langfuse, Palo Alto Networks acquiring Portkey).

---

## SaaS/Hosted Platforms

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



## Open-Source Equivalents & Tools



Free and open-source software (FOSS) LLM API proxies, ultra-fast Rust/Go gateways, self-hosted observability suites, semantic caches, and OpenTelemetry instrumentation libraries.



### Unified LLM Gateways & Multi-Provider API Proxies



* **[LiteLLM (BerriAI)](https://github.com)** - The premier open-source Python SDK and proxy server translating 100+ LLM APIs into the OpenAI format with virtual keys, spend tracking, and load balancing.

* **[Portkey AI Gateway (Open-Source Core)](https://github.com)** - Fast, lightweight open-source AI gateway written in TypeScript supporting multi-provider routing, automatic retries, fallbacks, and request logging.

* **[One API / New API](https://github.com)** - Popular open-source LLM API management and distribution gateway offering unified OpenAI-compatible endpoints, token billing, and channel balancing.

* **[Kong AI Gateway](https://github.com)** - Open-source enterprise API gateway extended with AI plugins for multi-LLM routing, token rate limiting, prompt decoration, and semantic caching.

* **[APISIX AI Gateway (Apache)](https://github.com)** - High-performance open-source cloud-native API gateway with native AI proxy, token-based throttling, and multi-provider failover plugins.

* **[BricksLLM](https://github.com)** - Cloud-native open-source AI gateway written in Go providing OpenAI-compatible routing, fine-grained rate limits, and spend enforcement.



### High-Performance Rust, Go & C++ AI Gateways



* **[Bifrost (Maxim AI)](https://github.com)** - Ultra-fast open-source LLM gateway written in Go delivering sub-millisecond overhead, semantic caching, MCP support, and unified provider routing.

* **[TensorZero](https://github.com)** - High-performance open-source data & learning flywheel written in Rust combining an LLM gateway, observability, optimization, and A/B experimentation.

* **[Envoy AI Gateway](https://github.com)** - Open-source Kubernetes-native AI gateway built on Envoy Proxy for scalable LLM traffic routing, token rate limiting, and upstream auth.

* **[llmgateway / neuro-san / Go-LLM-Proxy (OpenRouter Alternatives)](https://github.com)** - Open-source self-hosted AI gateway and knowledge platforms providing unified OpenAI-compatible model routing and access control.

* **[KubeAI](https://github.com)** - Open-source Kubernetes-native AI inference operator and OpenAI-compatible gateway featuring scale-from-zero and intelligent routing.



### Self-Hosted LLM Observability, Tracing & Monitoring Platforms



* **[Langfuse](https://github.com)** - Leading open-source LLM engineering and observability platform providing nested trace visualization, token/cost tracking, prompt management, and evals.

* **[Helicone (Open-Source Core)](https://github.com)** - Open-source LLM observability suite and proxy logging prompts, completions, latency, and USD costs with Docker self-hosting.

* **[Arize Phoenix](https://github.com)** - Open-source, OpenTelemetry-native AI observability and evaluation platform capturing LLM spans, retrieval traces, and latency metrics.

* **[Opik (Comet)](https://github.com)** - Open-source end-to-end LLM tracing, debugging, and evaluation platform engineered for high-throughput production trace logging.

* **[Lunary](https://github.com)** - Open-source production toolkit for LLM observability featuring agent tracing, cost analytics, prompt templates, and PII masking.

* **[Langtrace AI](https://github.com)** - Open-source OpenTelemetry-based observability platform tracking API latency, token usage, and traces across LLMs and vector databases.



### Dynamic Model Routers, Load Balancers & Semantic Caches



* **[RouteLLM (LMSYS)](https://github.com)** - Open-source framework by LMSYS for training and serving smart LLM routers that dynamically balance cost and response quality.

* **[Semantic Router (Aurelio Labs)](https://github.com)** - Superfast open-source decision-making layer using semantic vector spaces to route API queries deterministically without LLM latency.

* **[GPTCache](https://github.com)** - Open-source semantic cache library for storing LLM API responses and reducing duplicate token costs and response latency.

* **[vLLM Semantic Router / llm-d](https://github.com)** - Open-source Kubernetes-native distributed LLM inference scheduler and KV-cache-aware smart router for high-throughput serving.



### OpenTelemetry GenAI Instrumentation & Guardrail Middleware



* **[OpenLLMetry (Traceloop)](https://github.com)** - Open-source OpenTelemetry extensions providing instant observability into LLM calls, token counts, and latency for Grafana, Jaeger, and Datadog.

* **[OpenInference (Arize)](https://github.com)** - Open-source OpenTelemetry semantic conventions and auto-instrumentors for tracing LLM gateways, agents, and RAG pipelines.

* **[NeMo Guardrails (NVIDIA)](https://github.com)** - Open-source toolkit for adding programmable input/output safety rails and policy enforcement directly into LLM gateway pipelines.

* **[LLM Guard (Protect AI)](https://github.com)** - Comprehensive open-source security toolkit for sanitizing prompts, detecting prompt injections, and redacting PII at the API layer.



---



## Contributing



Contributions are welcome! Feel free to open a Pull Request to add more open-source LLM gateways, multi-provider API proxies, observability suites, or OpenTelemetry tools.



1. Fork the repository.

2. Add your project under the appropriate category with a concise description.

3. Submit a Pull Request.
