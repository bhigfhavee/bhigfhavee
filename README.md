<div align="center">
  <img src="assets/bhigfhavee-banner.svg" alt="Bhigfhavee — independent product builder, full-stack developer and creator of NOVARA" width="100%" />
</div>

<p align="center">
<a href="https://bhigfhavee-developer-portfolio.vercel.app/">Engineering portfolio</a> · <a href="https://github.com/bhigfhavee/novara-platform/tree/develop">NOVARA</a> · <a href="https://github.com/bhigfhavee?tab=repositories">Repositories</a>
</p>

# Bhigfhavee

Independent product builder and full-stack developer. I create web applications, AI integrations and business websites, with an emphasis on clear product direction, reliable interfaces, documented decisions and verifiable engineering progress.

## Current focus

| Project | Direction | Stage |
| :--- | :--- | :--- |
| **[NOVARA](https://github.com/bhigfhavee/novara-platform/tree/develop)** | My software platform connecting a shared Hub with dedicated products, beginning with Noxaya | Development preview |
| **[Queuecraft](https://github.com/bhigfhavee/queuecraft)** | Issue tracking with a browser-local guest workspace and authenticated cloud storage | Working guest demo; isolated Auth / REST / Redis tests passed on draft branch |
| **[Morrow Café](https://github.com/bhigfhavee/morrow-cafe)** | Responsive business website concept with order and booking workflows | Portfolio demo, not a commercial service |

## Project showcase

Actual interfaces captured December 29, 2026. These screenshots show their observed state, not production-readiness or feature-completeness claims. Account information and conversation history are excluded.

| NOVARA Hub | Noxaya by NOVARA |
| :---: | :---: |
| [![Development application directory; planned products marked coming soon](assets/novara-hub.jpg)](https://github.com/bhigfhavee/novara-platform/tree/develop) | [![Development assistant landing screen, cropped to exclude recent conversations](assets/novara-noxaya.jpg)](https://github.com/bhigfhavee/novara-platform/tree/develop) |
| Development application directory; planned capabilities are labeled coming soon. | Development assistant landing screen; cropped for privacy. |
| **Queuecraft** | **Morrow Café** |
| [![Live guest issue tracker displaying sample tickets](assets/queuecraft-demo.jpg)](https://queuecraft-demo.vercel.app/) | [![Café concept homepage](assets/morrow-cafe.jpg)](https://github.com/bhigfhavee/morrow-cafe) |
| Browser-local guest demo; sample data. | Fictional business website concept, not a real café or client claim. |

## NOVARA — flagship product

I created and own NOVARA. I invited [JAYJAYTGG (@JJTGG)](https://github.com/JJTGG) to provide technical assistance and contribute to development.

- **Hub:** account flows, authenticated routes, persisted workspaces and settings.
- **Noxaya:** development assistant with conversation UI, bounded web-search integration and document extraction.
- **Engineering:** authorization boundaries, usage controls, database tests, reviewed changes and application CI.

Selected implementation evidence:

| Work | Reviewed development merge |
| :--- | :--- |
| Web search integration | [#25](https://github.com/bhigfhavee/novara-platform/pull/25) |
| PDF and DOCX extraction | [#34](https://github.com/bhigfhavee/novara-platform/pull/34) |
| Conversation context budget | [#43](https://github.com/bhigfhavee/novara-platform/pull/43) |
| Responsive navigation and recovery | [#45](https://github.com/bhigfhavee/novara-platform/pull/45) |
| Timeout recovery and preview onboarding | [#46](https://github.com/bhigfhavee/novara-platform/pull/46) |
| Source provenance and mobile math overflow | [#53](https://github.com/bhigfhavee/novara-platform/pull/53) |

[Development source](https://github.com/bhigfhavee/novara-platform/tree/develop) · [Architecture](https://github.com/bhigfhavee/novara-platform/blob/develop/docs/architecture/overview.md) · [My merged PRs](https://github.com/bhigfhavee/novara-platform/pulls?q=is%3Apr+author%3Abhigfhavee+is%3Amerged) · [Application CI](https://github.com/bhigfhavee/novara-platform/actions/runs/52940470716) · [Database tests](https://github.com/bhigfhavee/novara-platform/actions/runs/52940470702)

The linked application and isolated database CI runs passed on December 31, 2026, for development revision `2cf481c3` (236 application tests across 40 files). NOVARA is not a production launch; reliability, operational approvals and commercial readiness remain distinct release gates.

## Selected engineering and business builds

- **[Queuecraft](https://github.com/bhigfhavee/queuecraft)** — Node.js REST APIs, Supabase Auth, PostgreSQL ownership isolation, input validation and same-origin mutation checks. [Guest demo](https://queuecraft-demo.vercel.app/) · [Architecture](https://github.com/bhigfhavee/queuecraft/blob/main/docs/ARCHITECTURE.md) · [API reference](https://github.com/bhigfhavee/queuecraft/blob/main/docs/API.md). [Security draft #3](https://github.com/bhigfhavee/queuecraft/pull/3) adds distributed rate limiting, session recovery and real disposable Auth/REST/Redis integration tests. [Application CI: 41 passed, 1 skipped](https://github.com/bhigfhavee/queuecraft/actions/runs/52498811817); [isolated full-stack and RLS CI: passed](https://github.com/bhigfhavee/queuecraft/actions/runs/52498821079). Hosted private authentication, isolated configuration and release review remain pending; these changes are not deployed.
- **[Morrow Café](https://github.com/bhigfhavee/morrow-cafe)** — responsive menu, booking and order tickets, and a provider-mocked serverless notification integration. [Security draft #1](https://github.com/bhigfhavee/morrow-cafe/pull/1) adds shared abuse budgets; [12 tests passed](https://github.com/bhigfhavee/morrow-cafe/actions/runs/52487399584) using disposable Redis and mocked messaging. No real messages were sent; draft is not deployed.
- **[Adequate Couture](https://github.com/bhigfhavee/Adequate-couture-)** — React/TypeScript components, collection browsing and enquiry validation. [Demo](https://adequate-coutures.vercel.app/)
- **[Mona Matthews](https://github.com/bhigfhavee/Mona-matthews-demo)** — storefront navigation, filtering and client-side cart persistence. [Demo](https://mona-matthews-demo.vercel.app/)
- **[Whitestone Event](https://github.com/bhigfhavee/whitestone-event-demo)** — responsive venue concept, accessible navigation and local enquiry preview. [Demo](https://whitestone-event-demo.vercel.app/)

Business concepts are independent implementation examples, not claims of paid client work or production commerce.

## Engineering focus

| Discipline | Tools and practices |
| :--- | :--- |
| Application development | JavaScript, TypeScript, React, Next.js, HTML, CSS |
| Backend & data | Node.js, REST APIs, Supabase Auth, PostgreSQL, row-level security |
| Delivery | Tailwind CSS, responsive interfaces, Vite, Vercel |
| Quality | Git, review-based pull requests, Vitest, Node test runner, CI |

I define product boundaries, verify changes with tests and source evidence, and distinguish implemented functionality from planned capabilities. A separate private systems experiment explores local durable queues, worker leases, crash recovery and consistent backups; I do not claim production scale or public availability. I use AI-assisted development tools and contributor assistance where appropriate.

## Work with me

Available for **remote freelance projects and flexible part-time contracts** involving web applications, AI integration, business websites and focused software improvements.

[Engineering portfolio](https://bhigfhavee-developer-portfolio.vercel.app/)
