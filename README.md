# 李刚 / Bryan Li

### AI Product Manager · Agent-native product builder

I turn ambiguous workflows into products that can be used, inspected, and verified—not just feature lists or AI demos.

My recent work spans a privacy-first Chrome product, an enterprise AI coding workspace, an OpenCode-based maker workbench, a global short-drama MVP, and a safety layer for browser agents. Across them I own the product decision, interaction contract, agent-assisted execution, engineering evidence, and honest delivery boundary.

[![Focus Receipt CI](https://github.com/lisir202446/focus-receipt/actions/workflows/verify.yml/badge.svg)](https://github.com/lisir202446/focus-receipt/actions/workflows/verify.yml)
[![AI Workspace CI](https://github.com/lisir202446/codex/actions/workflows/verify.yml/badge.svg)](https://github.com/lisir202446/codex/actions/workflows/verify.yml)
[![Zingpop CI](https://github.com/lisir202446/zingpop/actions/workflows/verify.yml/badge.svg)](https://github.com/lisir202446/zingpop/actions/workflows/verify.yml)
[![Dramalio CI](https://github.com/lisir202446/dramalio/actions/workflows/verify.yml/badge.svg)](https://github.com/lisir202446/dramalio/actions/workflows/verify.yml)
[![Automation Core CI](https://github.com/lisir202446/ai-portal-automation/actions/workflows/verify.yml/badge.svg)](https://github.com/lisir202446/ai-portal-automation/actions/workflows/verify.yml)

## Five projects, five product decisions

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
| **Product judgment** | I state the user problem, the bet, non-goals, and delivery boundary before features. Focus Receipt's permission model and Dramalio's provider-pending scope are concrete examples. |
| **Agent-native execution** | Product specs become executable checks; coding agents work inside those contracts; CI, UX probes, and deployment checks verify the result. |
| **Self-directed ownership** | I cover discovery, interaction, implementation, testing, release, security, and operations instead of handing work across layers. |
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

这里的五个代表项目分别体现了：隐私与产品取舍、企业 AI 平台设计、开源项目二次产品化、全球化内容产品 MVP，以及浏览器 Agent 的安全执行边界。每个仓库都明确写出“为什么做、我做了什么、怎么验证、当前限制是什么”，方便面试官从任意入口检查我的真实能力。

## Contact

- GitHub: [@lisir202446](https://github.com/lisir202446)
- Best live product: [Focus Receipt on the Chrome Web Store](https://chromewebstore.google.com/detail/focus-receipt/kjhhfacjkkdnnaaobifhmaanjfpjhdim)
