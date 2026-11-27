# Awesome-LLM-Gateway-API-Observability

# Awesome-LLM-Gateway-API-Observability

Top LLM Gateway API Observability (Opensource) 🌟 Star if you like it! 🌟

A curated list of top LLM gateways, unified multi-provider API proxies, semantic caching & routing layers, API observability platforms, and OpenTelemetry tracing tools—featuring commercial SaaS/Hosted platforms alongside their open-source equivalents.

---

## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source Equivalents & Tools](#open-source-equivalents--tools)
  - [Unified LLM Gateways & Multi-Provider API Proxies](#unified-llm-gateways--multi-provider-api-proxies)
  - [High-Performance Rust, Go & C++ AI Gateways](#high-performance-rust-go--c-ai-gateways)
  - [Self-Hosted LLM Observability, Tracing & Monitoring Platforms](#self-hosted-llm-observability-tracing--monitoring-platforms)
  - [Dynamic Model Routers, Load Balancers & Semantic Caches](#dynamic-model-routers-load-balancers--semantic-caches)
  - [OpenTelemetry GenAI Instrumentation & Guardrail Middleware](#opentelemetry-genai-instrumentation--guardrail-middleware)
- [Contributing](#contributing)

---

## SaaS/Hosted Platforms

Commercial, cloud-hosted AI gateways, unified model routing APIs, managed proxy control planes, and enterprise LLM observability platforms.

* **[OpenRouter](https://openrouter.ai)** - Commercial unified API gateway providing instant access to hundreds of LLMs across providers with automated fallbacks, rate-limit pooling, and usage analytics.
* **[Portkey](https://portkey.ai)** - Enterprise AI gateway and observability platform featuring unified API routing, semantic caching, guardrails, virtual keys, and spend tracking.
* **[Helicone Cloud](https://helicone.ai)** - Managed LLM observability and proxy service capturing request logs, token costs, latency, caching, and user analytics via a one-line header change.
* **[Martian](https://withmartian.com)** - Dynamic commercial LLM router inspecting prompt complexity in real time to route requests to the highest-performing, lowest-cost model.
* **[LiteLLM Enterprise / BerriAI Cloud](https://litellm.ai)** - Commercial enterprise control plane and support for LiteLLM Proxy offering SSO, custom SLAs, virtual budget keys, and chargeback reporting.
* **[Cloudflare AI Gateway](https://cloudflare.com)** - Managed edge proxy sitting between applications and AI providers for unified analytics, response caching, rate limiting, and fallback routing.
* **[Langfuse Cloud](https://langfuse.com)** - Hosted enterprise LLM engineering and observability platform offering deep trace trees, prompt versioning, evaluations, and cost attribution.
* **[TrueFoundry AI Gateway](https://truefoundry.com)** - Enterprise ML/LLM deployment and AI gateway platform featuring unified model access, RBAC governance, rate limiting, and audit logs.
* **[Unify.ai](https://unify.ai)** - Cloud LLM routing and live benchmarking API that dynamically selects optimal model endpoints based on speed, cost, and quality thresholds.
* **[Keywords AI](https://keywordsai.co)** - Hosted LLM monitoring and unified API gateway built for real-time request logging, prompt management, and multi-provider failover.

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
