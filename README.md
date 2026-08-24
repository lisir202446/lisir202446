# 李刚 / Bryan Li

### AI Product Manager · Agent-native product builder

I turn ambiguous workflows into products that can be used, inspected, and verified—not just feature lists or AI demos.

My flagship work is [Keyloom](https://www.keyloom.top), a live growth, marketing, and sales intelligence platform that I took from product positioning to a complete developer journey and **3,000+ cumulative users**. It packages fragmented data, search, and API capabilities into hosted services that people and agents can discover, try, invoke, measure, and operate through one product.

My wider portfolio spans a privacy-first Chrome product, an enterprise AI coding workspace, an OpenCode-based maker workbench, a global short-drama MVP, and a safety layer for browser agents. Across them I own the product decision, interaction contract, agent-assisted execution, engineering evidence, and honest delivery boundary.

[![Keyloom — live](https://img.shields.io/badge/Keyloom-live-16a34a)](https://www.keyloom.top)
[![Focus Receipt CI](https://github.com/lisir202446/focus-receipt/actions/workflows/verify.yml/badge.svg)](https://github.com/lisir202446/focus-receipt/actions/workflows/verify.yml)
[![AI Workspace CI](https://github.com/lisir202446/codex/actions/workflows/verify.yml/badge.svg)](https://github.com/lisir202446/codex/actions/workflows/verify.yml)
[![Zingpop CI](https://github.com/lisir202446/zingpop/actions/workflows/verify.yml/badge.svg)](https://github.com/lisir202446/zingpop/actions/workflows/verify.yml)
[![Dramalio CI](https://github.com/lisir202446/dramalio/actions/workflows/verify.yml/badge.svg)](https://github.com/lisir202446/dramalio/actions/workflows/verify.yml)
[![Automation Core CI](https://github.com/lisir202446/ai-portal-automation/actions/workflows/verify.yml/badge.svg)](https://github.com/lisir202446/ai-portal-automation/actions/workflows/verify.yml)

## Six products, six product decisions

### [Keyloom](https://www.keyloom.top) — flagship 0→1 intelligence platform

**A live intelligence and capability platform for growth, marketing, sales teams, and the agents that support them.** Keyloom turns fragmented search services, data providers, and APIs into hosted capabilities with one discovery, invocation, metering, and delivery model.

[Live product](https://www.keyloom.top) · [Service catalog](https://www.keyloom.top/services) · [Documentation](https://www.keyloom.top/docs) · [Pricing](https://www.keyloom.top/pricing)

- **Why it exists:** teams and agents should not have to manage a different key, request format, billing model, and result schema for every external data source. The real product problem is turning scattered capabilities into a dependable path from question to evidence-backed action.
- **Product decision:** Keyloom is not another generic chat interface. It is a unified capability gateway with consistent authentication, service contracts, request IDs, synchronous invocation, asynchronous Jobs, structured results, usage visibility, and credit-based billing.
- **End-to-end journey:** users move from understanding a capability in the service catalog, to testing it in the Playground, creating an API key, invoking it in a workflow, monitoring Usage and Jobs, and following the same contract into production.
- **Capability portfolio:** I organized nine service families around real GTM tasks, including lead discovery and B2B contact verification, market and demand intelligence, company and supplier due diligence, brand and compliance risk, creator screening, product verification, competitive intelligence, SEO/GEO opportunities, and financial-event signals.
- **What I owned:** product positioning, user-problem framing, roadmap and prioritization; the service taxonomy; Console, Playground, API Key, Usage, Jobs, billing, and documentation journeys; and reusable agent workflows that define inputs, source combinations, tool orchestration, human review, and structured output.
- **Data productization:** the platform turns multi-source retrieval into cleaning, matching, deduplication, entity linking, classification, confidence and evidence fields, so an agent, salesperson, or enterprise system can use the result instead of manually reconciling tabs and spreadsheets.
- **Commercial outcome:** independently driven from 0→1 to a live product with **3,000+ cumulative users**, proving not only implementation ability but also product judgment, developer experience, growth, and operating ownership.
- **Current boundary:** Keyloom is a live commercial product, but its production source and provider integrations are private. The public evidence is the working product, service catalog, documentation, pricing, and complete user journey—not a claim that its production repository is open source.

### [Focus Receipt](https://github.com/lisir202446/focus-receipt) — flagship shipped product

A privacy-first Chrome focus timer that captures only the tabs a user explicitly selects and turns a session into a local receipt.

- **Decision:** useful focus context did not require browser-history access, host permissions, page content, or cloud storage.
- **Delivery:** live [Chrome Web Store listing](https://chromewebstore.google.com/detail/focus-receipt/kjhhfacjkkdnnaaobifhmaanjfpjhdim), plus a production-site source and build whose Vercel deployment is currently paused.
- **Evidence:** 46 automated tests, manifest checks, production build, permission audit, and CI.

### [Enterprise AI Coding Workspace](https://github.com/lisir202446/codex) — systems product case study

An independent multi-user AI coding workspace prototype with one isolated OpenVSCode environment per employee, plus an access portal, model gateway, usage budgets, and secret controls.

- **Decision:** enterprise adoption needed isolation, cost visibility, and operations controls before another chat UI.
- **Delivery:** Dockerized workspace lifecycle, per-user state, gateway routing, quotas, secrets, Nginx, and deployment runbooks.
- **Evidence:** 10 Node source-contract checks and 18 Python tests; upstream OpenVSCode ownership is explicitly separated.

### [Zingpop](https://github.com/lisir202446/zingpop) — transparent open-source adaptation

An OpenCode-based AI product workbench that helps non-technical makers begin with product intent, see agent progress, and move toward a presentable artifact.

- **Decision:** beginners need orientation and confidence before raw agent flexibility.
- **Delivery:** visual prompt workshop, hosted projects, local-folder sync, progress narrative, operator console, desktop packaging, and production guards.
- **Evidence:** 127 downstream commits after the recorded import baseline, focused app/desktop tests, executable UX contracts, and exact [upstream provenance](https://github.com/lisir202446/zingpop/blob/main/UPSTREAM.md).

### [Dramalio](https://github.com/lisir202446/dramalio) — global membership MVP

A localized short-drama discovery and viewing product with account, membership, episode, and operations flows.

- **Decision:** validate the complete viewer journey and content-operations model before pretending a licensed catalog existed.
- **Delivery:** responsive discovery, title/episode pages, watch flow, account and membership surfaces, i18n, and a Cloudflare worker boundary.
- **Evidence:** 31 tests, lint, worker type-check, and a 505-page production build. The paused public deployment is disclosed in the repository.

### [AI Portal Automation](https://github.com/lisir202446/ai-portal-automation) — bounded browser-agent primitive

A privacy-aware workflow recorder and deterministic playback core for AI-driven browser automation.

- **Decision:** an agent-generated workflow must be typed, reviewable, and secret-safe before it can control a browser.
- **Delivery:** explicit recording sessions, password/token redaction, URL credential cleanup, human handoff, and an injected browser-adapter boundary.
- **Evidence:** 5 behavior tests, strict TypeScript, clean-install CI, zero high-severity dependency findings, and a zero-finding secret scan.

## How I match an Agent-native product team

| What a strong team needs | Evidence in my work |
| --- | --- |
| **Product judgment** | I state the user problem, the bet, non-goals, and delivery boundary before features. Keyloom's unified capability model, Focus Receipt's permission model, and Dramalio's provider-pending scope are concrete examples. |
| **Agent-native execution** | Keyloom turns external data and tools into typed, reusable service contracts; across the portfolio, product specs become executable checks and CI, UX probes, and deployment checks verify the result. |
| **Self-directed ownership** | I cover discovery, positioning, interaction, implementation, testing, release, security, growth, and operations instead of handing work across layers. |
| **Commercial ownership** | I took Keyloom from 0→1 to a live developer product with 3,000+ cumulative users, connecting product architecture to onboarding, usage, billing, and repeatable GTM workflows. |
| **Long-term and cultural fit** | I document limits and upstream ownership openly. Zingpop and the AI workspace separate inherited work from my contribution instead of obscuring it. |
| **Global view and high standards** | Privacy, reproducibility, localization, isolation, secret handling, and CI are treated as product quality—not cleanup work. |

## Working style

```text
Ambiguous problem
  → product judgment and non-goals
  → user-facing contract and architecture
  → agent-assisted implementation
  → tests, security checks, and real build
  → honest demo, ownership, and operating limits
```

I am especially interested in AI products where the difficult work is not “adding a model,” but designing the collaboration between people, agents, tools, data, and business outcomes.

## 中文简介

我是李刚，AI 产品经理与 Agent-native 产品实践者。我擅长把模糊需求拆成可验证的产品判断、交互契约和交付证据，并使用 AI Agent 协同完成从 0 到 1 的产品、工程、测试与上线准备。

**[Keyloom](https://www.keyloom.top) 是我最重要的代表项目。**我独立推进其从 0 到 1，完成产品定位、九类服务目录、Console、Playground、API Key、Usage、Jobs、计费与开发文档等完整开发者链路，并将人物与企业研究、B2B 情报、商品核验、品牌保护、创作者尽调、SEO/GEO 等复杂数据任务产品化为 Agent 可调用、可计量、可复用的托管服务，累计用户 **3,000+**。

这里的六个代表产品分别体现了：商业化数据与工具平台、隐私与产品取舍、企业 AI 平台设计、开源项目二次产品化、全球化内容产品 MVP，以及浏览器 Agent 的安全执行边界。每个案例都明确写出“为什么做、我负责什么、如何运行、怎样验证、当前边界是什么”，方便面试官从任意入口检查我的真实能力。

## Contact

- GitHub: [@lisir202446](https://github.com/lisir202446)
- Flagship live product: [Keyloom — Growth, Marketing & Sales Intelligence](https://www.keyloom.top)
- Shipped Chrome product: [Focus Receipt on the Chrome Web Store](https://chromewebstore.google.com/detail/focus-receipt/kjhhfacjkkdnnaaobifhmaanjfpjhdim)
