<p align="right">
  <a href="./README.md">English</a> · <strong>Português</strong> · <a href="./README.es.md">Español</a>
</p>

# Oi, eu sou o Pedro Ivo

[![LinkedIn](https://img.shields.io/badge/LinkedIn-pedroyvo-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/pedroyvo)
[![GitHub](https://img.shields.io/badge/GitHub-pedryvo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/pedryvo)
[![Rust](https://img.shields.io/badge/Rust-Systems_%26_Backends-b7410e?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-Full--Stack-CC0000?style=flat-square&logo=rubyonrails&logoColor=white)](https://rubyonrails.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Next.js_%26_Node-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

**Engenheiro de Software · Sistemas & Arquitetura Backend · Rust, Ruby on Rails & TypeScript**  
Vitória da Conquista, Bahia, Brasil · Português (nativo) · Inglês (profissional completo) · Espanhol (intermediário)

Sou engenheiro de software em Vitória da Conquista, Bahia. Mexo com Linux desde 2009 e atuo profissionalmente há **mais de 4 anos com Ruby on Rails**, além de **Rust** e **TypeScript**.

No dia a dia, gosto de trabalhar em projetos que precisam ser rápidos, confiáveis ou genuinamente divertidos de construir: infraestrutura de pagamentos e migrações de Node.js para Rust no trabalho, e engenharia reversa clean-room, desktops Wayland e ferramentas de áudio em tempo real fora do expediente.

Curto transformar sistemas legados complicados em código limpo e previsível, e valorizo comunicação direta e transparente com quem trabalha comigo.

---

## Projetos Open-Source em Destaque

- **[`rrt2-decomp`](https://github.com/pedryvo/rrt2-decomp)** *(Rust · wgpu · Ghidra · Unicorn x86 · 42★)*  
  Engenharia reversa clean-room e reimplementação moderna multiplataforma em Rust de *Railroad Tycoon II Platinum* (1998). Traz renderizador isométrico próprio em `wgpu` (1080p/4K nativo), harness de testes diferenciais com emulador x86 (Unicorn), núcleo de simulação determinístico validado campo a campo em 131 savegames, multiplayer TCP lockstep, editor de mapas/cenários e tradução para 6 idiomas.

- **[`krystal`](https://github.com/pedryvo/krystal)** *(Rust · Wayland · Smithay)*  
  Ambiente desktop Wayland clean-room em Rust que traz de volta a estética Frutiger Aero, Plastik e Aqua com renderização HiDPI 4K nativa, áreas de trabalho virtuais animadas, equalizador PipeWire de 10 bandas, ditado via Superwhisper e suporte nativo a IA/MCP.

- **[`radiowebfacility`](https://github.com/pedryvo/radiowebfacility)** *(Rust · Áudio DSP · Icecast2 / Shoutcast)*  
  Estúdio de transmissão ao vivo em Rust para Icecast2 (resiliente a VPN) e Shoutcast v1/v2, com mixer DSP em tempo real, encoder MP3, busca fuzzy na biblioteca e Auto-DJ.

- **[`comanche3-decomp`](https://github.com/pedryvo/comanche3-decomp)** *(Rust · Renderização Voxel · 4★)*  
  Engenharia reversa e reimplementação moderna em Rust de *Comanche 3*, com terreno em voxel e protótipo de voo jogável em 1080p/4K.

- **[`outpost2`](https://github.com/pedryvo/outpost2)** *(Rust · WebAssembly · HTML5 Canvas)*  
  Engenharia reversa e port web de *Outpost 2: Divided Destiny* (Sierra, 1997), com simulação RTS nativa e HUD moderna.

- **[`clipefacil`](https://github.com/pedryvo/clipefacil)** *(Ruby on Rails · Whisper · Ollama · yt-dlp)*  
  Gerador automático de cortes verticais (9:16) a partir de vídeos do YouTube usando `yt-dlp`, transcrição palavra a palavra com Whisper, detecção de rostos e segmentação de tópicos com LLM local via Ollama.

---

## Destaques de Produção & Arquitetura

- **Orquestração de Pagamentos & Antifraude (Rust)**  
  Arquitetei e endureci um gateway de pagamentos e ledger em Rust:
  - **Circuit breakers** por provedor e operação com janelas de sonda, telemetria CloudWatch EMF e alertas automáticos;
  - **Buckets de velocidade de cartão** pré-provedor (`429 VELOCITY_LIMIT_EXCEEDED` com `Retry-After`) e limites de cobrança por cliente/moeda;
  - **Máquinas de estado de chargeback e disputa** integradas aos provedores, transactional outbox/Kafka e webhooks de saída;
  - Console operacional com TOTP 2FA (proteção contra replay), bloqueio de conta, RBAC, CSRF e streams SSE, apoiado por PostgreSQL, specs OpenAPI, ADRs e **mutation testing** no CI.

- **Migração de Backend Node.js para Rust (Rust / TypeScript)**  
  Liderei a migração de um backend de alta vazão de Node.js/TypeScript para Rust com auditoria de paridade commit a commit em split de coprodução, atribuição de afiliados, assinaturas recorrentes, exportação de privacidade LGPD/GDPR e testes de carga, junto com infraestrutura Cloudflare/AWS para API, painel de criadores e portal de alunos.

- **Ruby on Rails & Produtos Full-Stack**  
  - **Rails 8 & Hotwire**: APIs, processamento em lote em background (`clipefacil`, `vikapp`) e otimização de suíte RSpec (`vcanews-mobile`, reduzindo o tempo total de **3m45s para 1.18s**).
  - **Next.js & TypeScript**: Aplicações full-stack web e mobile com Prisma, PostgreSQL, Docker Compose e fluxos com IA (`pharmarket`, `alugarcacamba`, `DestinyMatrix`, `vcanews-nextjs`, `aivohomepage`).

---

## Experiência

**Fundador & Engenheiro de Software (IA & Automação)** · *Ai-vo Labs* · Ago 2025 a Fev 2026  
Fundei e conduzi uma consultoria de desenvolvimento de software e soluções com IA: apps web e APIs em Ruby on Rails, Node.js e Next.js; chatbots e agentes com LLMs; automações com n8n e orquestração de APIs; deploys em AWS/Vercel com CI/CD; MVPs rápidos e consultoria de arquitetura.

**Desenvolvedor Ruby on Rails** · *Órulo* · Abr 2024 a Jul 2025  
- Desenvolvi filtros avançados de busca imobiliária com **Elasticsearch**, melhorando performance e experiência de uso;
- Criei fluxos de solicitação e aprovação de alteração de dados, reduzindo trabalho manual;
- Implementei e otimizei integrações com **CRMs** externos para sincronização confiável de imóveis e leads;
- Corrigi gargalos em APIs e background jobs, refatorei código legado e conduzi code reviews e testes.

**Desenvolvedor Ruby on Rails** · *Nexoos* · Nov 2021 a Out 2023  
- Levei um **produto financeiro B2B do MVP para produção** (antecipação de recebíveis) com serviços escaláveis e APIs REST;
- Migrei lógica de serviços para **AWS Lambda**, aumentando escalabilidade e reduzindo custos de infraestrutura;
- Mantive alta cobertura de testes em **RSpec** para operações financeiras e apliquei princípios SOLID em time ágil.

**Desenvolvedor Ruby on Rails** · *Envixo* · Fev 2020 a Jun 2020  
Manutenção de Rails legado, automação de importação de dados com Roo e integrações com APIs **Magento / Shopify**.

<details>
<summary><b>Experiências anteriores (2009 a 2019)</b></summary>

- **Técnico de TI** · *Câmara Municipal de Vitória da Conquista* · Jan 2015 a Fev 2019  
  Servidores e estações Ubuntu Linux, suporte a sistemas legislativos; criei um **servidor de clonagem de imagem que reduziu o tempo de manutenção de um dia inteiro para cerca de 15 minutos**.
- **Estagiário** · *Receita Federal do Brasil* · Jun 2012 a Jun 2014  
  Customização de intranet em Python Zope/Plone, rede social interna baseada em Noosfero e **conversão de base COBOL para Excel com scripts AWK**.
- **Estagiário** · *Faculdade Juvêncio Terra* · Jun 2009 a Fev 2011  
  Montagem e manutenção de hardware, supervisão de laboratórios de informática e apoio audiovisual.

</details>

---

## Stack Principal & Práticas

| Área | Tecnologias & Práticas |
|---|---|
| **Linguagens** | Rust (edição 2024), Ruby, TypeScript / JavaScript, SQL, Bash, Assembly x86 (leitura/engenharia reversa) |
| **Backend & Sistemas** | Axum / Tokio, Ruby on Rails 8, Sinatra, Node.js, Next.js, REST & OpenAPI, Transactional Outbox, Kafka, SSE, Sidekiq |
| **Desktop, Áudio & Gráficos** | Wayland (Smithay), `wgpu`, WebAssembly, PipeWire, DSP, Icecast2 / Shoutcast |
| **Frontend & Mobile** | Hotwire, Next.js / React, React Native (Expo), Vue.js, Tailwind CSS |
| **Dados & Storage** | PostgreSQL, MySQL, Redis, Elasticsearch, Prisma, SQLx, formatos binários dBase/Clipper, S3 / ActiveStorage |
| **IA & Automação** | Integrações com LLMs (OpenAI, Ollama), Whisper, chatbots e agentes, MCP, workflows n8n |
| **Testes & Engenharia Reversa** | Ghidra, REA MCP, emulação x86 com Unicorn, Mutation Testing, RSpec / Capybara, TDD, Wiremock, testes de carga |
| **DevOps & Cloud** | AWS (Lambda, CloudWatch), Cloudflare, Vercel, Docker & Docker Compose, GitHub Actions, Linux |

---

## Formação

- **CST em Análise e Desenvolvimento de Sistemas**, *UNINTER Centro Universitário Internacional* (2016 a 2018)

---

## Vamos conversar

- **LinkedIn**: [linkedin.com/in/pedroyvo](https://linkedin.com/in/pedroyvo)
- **Email**: [pedryvo@gmail.com](mailto:pedryvo@gmail.com)
