<p align="right">
  <strong>English</strong> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.es.md">Español</a>
</p>

# Hey, I'm Pedro Ivo

[![LinkedIn](https://img.shields.io/badge/LinkedIn-pedroyvo-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/pedroyvo)
[![GitHub](https://img.shields.io/badge/GitHub-pedryvo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/pedryvo)
[![Rust](https://img.shields.io/badge/Rust-Systems_%26_Backends-b7410e?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-Full--Stack-CC0000?style=flat-square&logo=rubyonrails&logoColor=white)](https://rubyonrails.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Next.js_%26_Node-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

**Software Engineer · Systems & Backend Architecture · Rust, Ruby on Rails & TypeScript**  
Vitória da Conquista, Bahia, Brazil · Portuguese (native) · English (full professional) · Spanish (working proficiency)

I'm a software engineer from Vitória da Conquista, Bahia. I've been tinkering with Linux since 2009 and shipping software professionally for **4+ years with Ruby on Rails**, alongside **Rust** and **TypeScript**.

Most days you'll find me working on things that need to be fast, reliable, or just genuinely fun to build: payment infrastructure and Node.js-to-Rust migrations at work, and clean-room reverse engineering, Wayland desktops, or real-time audio tools after hours.

I enjoy turning messy legacy systems into clean, predictable code, and I value straightforward communication with the people I build with.

---

## Featured Open-Source Projects

- **[`rrt2-decomp`](https://github.com/pedryvo/rrt2-decomp)** *(Rust · wgpu · Ghidra · Unicorn x86 · 42★)*  
  Clean-room reverse engineering and modern cross-platform Rust reimplementation of *Railroad Tycoon II Platinum* (1998). Includes a custom `wgpu` isometric renderer (native 1080p/4K), a differential x86 emulator test harness (Unicorn), a deterministic simulation core checked field-by-field across 131 savegame scenarios, lockstep TCP multiplayer, map/scenario editor, and 6-language localization.

- **[`krystal`](https://github.com/pedryvo/krystal)** *(Rust · Wayland · Smithay)*  
  Clean-room Wayland desktop environment bringing back Frutiger Aero, Plastik, and Aqua aesthetics with native 4K HiDPI rendering, animated virtual desktops, a 10-band PipeWire EQ, Superwhisper dictation integration, and native MCP AI support.

- **[`radiowebfacility`](https://github.com/pedryvo/radiowebfacility)** *(Rust · Audio DSP · Icecast2 / Shoutcast)*  
  Live broadcast studio built in Rust for Icecast2 (VPN-resilient) and Shoutcast v1/v2, featuring a real-time DSP mixer, MP3 encoder, fuzzy library search, and Auto-DJ.

- **[`comanche3-decomp`](https://github.com/pedryvo/comanche3-decomp)** *(Rust · Voxel Rendering · 4★)*  
  Reverse engineering and modern Rust reimplementation of *Comanche 3*, with voxel terrain rendering and a playable 1080p/4K flight prototype.

- **[`outpost2`](https://github.com/pedryvo/outpost2)** *(Rust · WebAssembly · HTML5 Canvas)*  
  Reverse engineering and web port of Sierra's 1997 *Outpost 2: Divided Destiny*, with native RTS simulation and a modern HUD.

- **[`clipefacil`](https://github.com/pedryvo/clipefacil)** *(Ruby on Rails · Whisper · Ollama · yt-dlp)*  
  Automated YouTube-to-vertical (9:16) clip generator using `yt-dlp`, word-level Whisper transcription, face detection, and local LLM topic segmentation via Ollama.

---

## What I've Built in Production

- **Payment Orchestration & Anti-Fraud Core (Rust)**  
  Designed and hardened a payment gateway and ledger system in Rust:
  - Per-provider and per-operation **circuit breakers** with probe windows, CloudWatch EMF telemetry, and automated alerting;
  - Pre-provider **card velocity anti-fraud buckets** (`429 VELOCITY_LIMIT_EXCEEDED` with `Retry-After`) and per-customer/currency billing limits;
  - End-to-end **chargeback & dispute state machines** integrated with payment providers, transactional outbox/Kafka events, and outbound webhooks;
  - Operator console with TOTP 2FA (replay protection), account lockout, RBAC, CSRF, and SSE live streams, backed by PostgreSQL, OpenAPI specs, ADRs, and **mutation testing** in CI.

- **Node.js-to-Rust Backend Migration (Rust / TypeScript)**  
  Led a backend migration from Node.js/TypeScript to Rust with commit-by-commit parity checks across co-production revenue splits, affiliate attribution, recurring subscriptions, LGPD/GDPR privacy exports, and load testing, alongside Cloudflare/AWS infrastructure for the API, creator dashboard, and student portal.

- **Ruby on Rails & Full-Stack Products**  
  - **Rails 8 & Hotwire**: APIs, background batch processing (`clipefacil`, `vikapp`), and RSpec suite optimization (`vcanews-mobile`, cutting full suite runtime from **3m45s to 1.18s**).
  - **Next.js & TypeScript**: Full-stack web and mobile apps with Prisma, PostgreSQL, Docker Compose networking, and AI workflows (`pharmarket`, `alugarcacamba`, `DestinyMatrix`, `vcanews-nextjs`, `aivohomepage`).

---

## Experience

**Founder & Software Engineer (AI & Automation)** · *Ai-vo Labs* · Aug 2025 to Feb 2026  
Built and ran a software development and AI consultancy: web apps and APIs in Ruby on Rails, Node.js, and Next.js; LLM-powered chatbots and agents; n8n automations and API orchestration; AWS/Vercel deployments with CI/CD; rapid MVPs and architecture consulting.

**Ruby on Rails Developer** · *Órulo* · Apr 2024 to Jul 2025  
- Built advanced real-estate search filters with **Elasticsearch**, improving query performance and UX;
- Created data-change request workflows with approvals, cutting down manual operations;
- Built and tuned integrations with external **CRMs** for reliable property and lead sync;
- Tracked down bottlenecks in APIs and background jobs, refactored legacy code, and led code reviews and testing.

**Ruby on Rails Developer** · *Nexoos* · Nov 2021 to Oct 2023  
- Took a **B2B financial product from MVP to production** (receivables anticipation) with scalable backend services and REST APIs;
- Migrated service logic to **AWS Lambda**, improving scalability and lowering infrastructure costs;
- Maintained high **RSpec** coverage for financial operations and applied SOLID principles inside an agile team.

**Ruby on Rails Developer** · *Envixo* · Feb 2020 to Jun 2020  
Legacy Rails maintenance, automated data imports with Roo, and **Magento / Shopify** API integrations.

<details>
<summary><b>Earlier experience (2009 to 2019)</b></summary>

- **IT Technician** · *Câmara Municipal de Vitória da Conquista* · Jan 2015 to Feb 2019  
  Ubuntu Linux servers and workstations, legislative systems support; built a **system-image cloning server that cut maintenance time from a full day to about 15 minutes**.
- **Intern** · *Receita Federal do Brasil* · Jun 2012 to Jun 2014  
  Intranet frontend customization on Python Zope/Plone, Noosfero-based internal social network, and **COBOL database to Excel conversion using AWK scripts**.
- **Intern** · *Faculdade Juvêncio Terra* · Jun 2009 to Feb 2011  
  Hardware assembly and maintenance, computer lab supervision, and AV equipment setup.

</details>

---

## Core Stack & Practices

| Domain | Technologies & Practices |
|---|---|
| **Languages** | Rust (2024 edition), Ruby, TypeScript / JavaScript, SQL, Bash, x86 Assembly (reading/RE) |
| **Backend & Systems** | Axum / Tokio, Ruby on Rails 8, Sinatra, Node.js, Next.js, REST & OpenAPI, Transactional Outbox, Kafka, SSE, Sidekiq |
| **Desktop, Audio & Graphics** | Wayland (Smithay), `wgpu`, WebAssembly, PipeWire, DSP, Icecast2 / Shoutcast |
| **Frontend & Mobile** | Hotwire, Next.js / React, React Native (Expo), Vue.js, Tailwind CSS |
| **Data & Storage** | PostgreSQL, MySQL, Redis, Elasticsearch, Prisma, SQLx, dBase/Clipper binary formats, S3 / ActiveStorage |
| **AI & Automation** | LLM integrations (OpenAI, Ollama), Whisper, chatbots & agents, MCP, n8n workflows |
| **Testing & Reverse Engineering** | Ghidra, REA MCP, Unicorn x86 emulation, Mutation Testing, RSpec / Capybara, TDD, Wiremock, Load Testing |
| **DevOps & Cloud** | AWS (Lambda, CloudWatch), Cloudflare, Vercel, Docker & Docker Compose, GitHub Actions, Linux |

---

## Education

- **Associate Degree (CST) in Systems Analysis and Development**, *UNINTER Centro Universitário Internacional* (2016 to 2018)

---

## Let's Connect

- **LinkedIn**: [linkedin.com/in/pedroyvo](https://linkedin.com/in/pedroyvo)
- **Email**: [pedryvo@gmail.com](mailto:pedryvo@gmail.com)
