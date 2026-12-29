<p align="right">
  <a href="./README.md">English</a> · <a href="./README.pt-BR.md">Português</a> · <strong>Español</strong>
</p>

# Hola, soy Pedro Ivo

[![LinkedIn](https://img.shields.io/badge/LinkedIn-pedroyvo-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/pedroyvo)
[![GitHub](https://img.shields.io/badge/GitHub-pedryvo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/pedryvo)
[![Rust](https://img.shields.io/badge/Rust-Systems_%26_Backends-b7410e?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-Full--Stack-CC0000?style=flat-square&logo=rubyonrails&logoColor=white)](https://rubyonrails.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Next.js_%26_Node-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

**Ingeniero de Software · Sistemas & Arquitectura Backend · Rust, Ruby on Rails & TypeScript**  
Vitória da Conquista, Bahía, Brasil · Portugués (nativo) · Inglés (profesional completo) · Español (intermedio)

Soy ingeniero de software en Vitória da Conquista, Bahía. Trabajo con Linux desde 2009 y llevo **más de 4 años desarrollando profesionalmente con Ruby on Rails**, junto con **Rust** y **TypeScript**.

La mayoría de los días me encontrarás construyendo cosas que necesitan ser rápidas, confiables o simplemente divertidas de hacer: infraestructura de pagos y migraciones de Node.js a Rust en el trabajo, e ingeniería inversa clean-room, escritorios Wayland o herramientas de audio en tiempo real en mi tiempo libre.

Disfruto convertir sistemas legados complejos en código limpio y predecible, y valoro la comunicación directa y transparente con el equipo.

---

## Proyectos Open-Source Destacados

- **[`rrt2-decomp`](https://github.com/pedryvo/rrt2-decomp)** *(Rust · wgpu · Ghidra · Unicorn x86 · 42★)*  
  Ingeniería inversa clean-room y reimplementación moderna multiplataforma en Rust de *Railroad Tycoon II Platinum* (1998). Incluye renderizador isométrico propio en `wgpu` (1080p/4K nativo), pruebas diferenciales con emulador x86 (Unicorn), núcleo de simulación determinístico validado campo por campo en 131 partidas guardadas, multijugador TCP lockstep, editor de mapas/escenarios y traducción a 6 idiomas.

- **[`krystal`](https://github.com/pedryvo/krystal)** *(Rust · Wayland · Smithay)*  
  Entorno de escritorio Wayland clean-room en Rust que recupera la estética Frutiger Aero, Plastik y Aqua con renderizado HiDPI 4K nativo, escritorios virtuales animados, ecualizador PipeWire de 10 bandas, dictado con Superwhisper y soporte nativo de IA/MCP.

- **[`radiowebfacility`](https://github.com/pedryvo/radiowebfacility)** *(Rust · Audio DSP · Icecast2 / Shoutcast)*  
  Estudio de transmisión en vivo en Rust para Icecast2 (resiliente a VPN) y Shoutcast v1/v2, con mezclador DSP en tiempo real, codificador MP3, búsqueda difusa en la biblioteca y Auto-DJ.

- **[`comanche3-decomp`](https://github.com/pedryvo/comanche3-decomp)** *(Rust · Renderizado Voxel · 4★)*  
  Ingeniería inversa y reimplementación moderna en Rust de *Comanche 3*, con terreno voxel y un prototipo de vuelo jugable en 1080p/4K.

- **[`outpost2`](https://github.com/pedryvo/outpost2)** *(Rust · WebAssembly · HTML5 Canvas)*  
  Ingeniería inversa y port web de *Outpost 2: Divided Destiny* (Sierra, 1997), con simulación RTS nativa y HUD moderna.

- **[`clipefacil`](https://github.com/pedryvo/clipefacil)** *(Ruby on Rails · Whisper · Ollama · yt-dlp)*  
  Generador automático de clips verticales (9:16) desde YouTube con `yt-dlp`, transcripción palabra por palabra con Whisper, detección de rostros y segmentación de temas con LLM local usando Ollama.

---

## Proyectos en Producción & Arquitectura

- **Orquestación de Pagos y Antifraude (Rust)**  
  Arquitecté y fortalecí una pasarela de pagos y sistema de ledger en Rust:
  - **Circuit breakers** por proveedor y operación con ventanas de prueba, telemetría CloudWatch EMF y alertas automáticas;
  - **Buckets de velocidad de tarjeta** previos al proveedor (`429 VELOCITY_LIMIT_EXCEEDED` con `Retry-After`) y límites de cobro por cliente y moneda;
  - **Máquinas de estado de contracargos y disputas** integradas con proveedores, transactional outbox/Kafka y webhooks salientes;
  - Consola operativa con TOTP 2FA (protección contra replay), bloqueo de cuentas, RBAC, CSRF y streams SSE, sobre PostgreSQL, specs OpenAPI, ADRs y **mutation testing** en CI.

- **Migración de Backend Node.js a Rust (Rust / TypeScript)**  
  Lideré la migración de un backend de alto rendimiento de Node.js/TypeScript a Rust con auditoría de paridad commit por commit en reparto de ingresos de coproducción, atribución de afiliados, suscripciones recurrentes, exportaciones LGPD/GDPR y pruebas de carga, junto con infraestructura Cloudflare/AWS.

- **Ruby on Rails y Productos Full-Stack**  
  - **Rails 8 & Hotwire**: APIs, procesamiento en lote en segundo plano (`clipefacil`, `vikapp`) y optimización de pruebas RSpec (`vcanews-mobile`, reduciendo el tiempo total de **3m45s a 1.18s**).
  - **Next.js & TypeScript**: Aplicaciones web y móviles full-stack con Prisma, PostgreSQL, Docker Compose y flujos con IA (`pharmarket`, `alugarcacamba`, `DestinyMatrix`, `vcanews-nextjs`, `aivohomepage`).

---

## Experiencia

**Fundador & Ingeniero de Software (IA & Automatización)** · *Ai-vo Labs* · Ago 2025 a Feb 2026  
Fundé y dirigí una consultoría de desarrollo de software y soluciones de IA: aplicaciones web y APIs en Ruby on Rails, Node.js y Next.js; chatbots y agentes con LLMs; automatizaciones con n8n y orquestación de APIs; despliegues en AWS/Vercel con CI/CD; MVPs rápidos y consultoría de arquitectura.

**Desarrollador Ruby on Rails** · *Órulo* · Abr 2024 a Jul 2025  
- Construí filtros avanzados de búsqueda inmobiliaria con **Elasticsearch**, mejorando el rendimiento y la experiencia de usuario;
- Diseñé flujos de solicitud y aprobación de cambios de datos, reduciendo operaciones manuales;
- Desarrollé y optimicé integraciones con **CRMs** externos para sincronización confiable de propiedades y leads;
- Corregí cuellos de botella en APIs y tareas en segundo plano, refactoricé código legado y lideré revisiones de código y pruebas.

**Desarrollador Ruby on Rails** · *Nexoos* · Nov 2021 a Oct 2023  
- Llevé un **producto financiero B2B del MVP a producción** (anticipo de cuentas por cobrar) con servicios escalables y APIs REST;
- Migré lógica de servicios a **AWS Lambda**, mejorando la escalabilidad y reduciendo costos de infraestructura;
- Mantuve alta cobertura con **RSpec** para operaciones financieras y apliqué principios SOLID en un equipo ágil.

**Desarrollador Ruby on Rails** · *Envixo* · Feb 2020 a Jun 2020  
Mantenimiento de Rails legado, automatización de importación de datos con Roo e integraciones con APIs **Magento / Shopify**.

<details>
<summary><b>Experiencia anterior (2009 a 2019)</b></summary>

- **Técnico de TI** · *Câmara Municipal de Vitória da Conquista* · Ene 2015 a Feb 2019  
  Servidores y estaciones Ubuntu Linux, soporte a sistemas legislativos; creé un **servidor de clonación de imágenes que redujo el tiempo de mantenimiento de un día completo a unos 15 minutos**.
- **Pasante** · *Receita Federal do Brasil* · Jun 2012 a Jun 2014  
  Personalización de intranet en Python Zope/Plone, red social interna con Noosfero y **conversión de bases COBOL a Excel con scripts AWK**.
- **Pasante** · *Faculdade Juvêncio Terra* · Jun 2009 a Feb 2011  
  Ensamblaje y mantenimiento de hardware, supervisión de laboratorios y soporte audiovisual.

</details>

---

## Stack Principal & Prácticas

| Área | Tecnologías & Prácticas |
|---|---|
| **Lenguajes** | Rust (edición 2024), Ruby, TypeScript / JavaScript, SQL, Bash, Assembly x86 (lectura/ingeniería inversa) |
| **Backend & Sistemas** | Axum / Tokio, Ruby on Rails 8, Sinatra, Node.js, Next.js, REST & OpenAPI, Transactional Outbox, Kafka, SSE, Sidekiq |
| **Desktop, Audio & Gráficos** | Wayland (Smithay), `wgpu`, WebAssembly, PipeWire, DSP, Icecast2 / Shoutcast |
| **Frontend & Móvil** | Hotwire, Next.js / React, React Native (Expo), Vue.js, Tailwind CSS |
| **Datos & Almacenamiento** | PostgreSQL, MySQL, Redis, Elasticsearch, Prisma, SQLx, formatos binarios dBase/Clipper, S3 / ActiveStorage |
| **IA & Automatización** | Integraciones con LLMs (OpenAI, Ollama), Whisper, chatbots y agentes, MCP, flujos n8n |
| **Testing & Ingeniería Inversa** | Ghidra, REA MCP, emulación x86 con Unicorn, Mutation Testing, RSpec / Capybara, TDD, Wiremock, pruebas de carga |
| **DevOps & Cloud** | AWS (Lambda, CloudWatch), Cloudflare, Vercel, Docker & Docker Compose, GitHub Actions, Linux |

---

## Formación

- **CST en Análisis y Desarrollo de Sistemas**, *UNINTER Centro Universitário Internacional* (2016 a 2018)

---

## Conectemos

- **LinkedIn**: [linkedin.com/in/pedroyvo](https://linkedin.com/in/pedroyvo)
- **Email**: [pedryvo@gmail.com](mailto:pedryvo@gmail.com)
