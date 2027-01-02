<div align="center">

<img src="banner.svg" alt="Carlos Chavarria banner" width="100%" />

<a href="https://git.io/typing-svg">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3500&pause=1200&color=E89BA0&center=true&vCenter=true&width=700&lines=Building+and+scaling+web+%26+cloud+products;Vue+%C2%B7+Nuxt+%C2%B7+Node.js+%C2%B7+Python+%C2%B7+.NET;Web%2C+desktop+%26+cross-platform+apps;AI+integration+%C2%B7+MCP+%C2%B7+real-time+systems;MSc+in+Artificial+Intelligence+(in+progress)" />
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3500&pause=1200&color=73292D&center=true&vCenter=true&width=700&lines=Building+and+scaling+web+%26+cloud+products;Vue+%C2%B7+Nuxt+%C2%B7+Node.js+%C2%B7+Python+%C2%B7+.NET;Web%2C+desktop+%26+cross-platform+apps;AI+integration+%C2%B7+MCP+%C2%B7+real-time+systems;MSc+in+Artificial+Intelligence+(in+progress)" alt="Typing animation" />
  </picture>
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-carlos--chavarria.devhubteam.com-0A0A0A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://carlos-chavarria.devhubteam.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Carlos%20Chavarria-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/carlos-chavarria-mujica)
[![Email](https://img.shields.io/badge/Email-carloseduardo7366@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:carloseduardo7366@gmail.com)

</div>

---

## 👋 About me

Full Stack Developer and Computer Systems Engineer (**Top 10% of my class**) with **3+ years** of experience building, modernizing and scaling software on **AWS and Azure**. I work across the stack and across platforms: cloud SaaS products on the web, **desktop enterprise systems** in C# and Windows Forms, and cross-platform apps with **.NET MAUI, Blazor and ASP.NET Core**. I'm based in Trujillo, Peru, and work remotely with teams in Spain.

I like the unglamorous parts of software that make products last: data migrations, performance, testing, code quality and CI/CD. Lately I've been focused on **integrating AI into real products** (prompts, context handling, MCP servers) and on helping teams adopt it in a structured way.

- 🔭 **Now:** building **Unelia**, a production AI-powered CRM SaaS, at Pointer Legal
- 🛠️ **On the side:** [**Momentum PDF**](https://momentumpdf.com), a privacy-first PDF toolkit for web and native apps (merge and compress are live); [**AI Local Hub**](https://carlos-chavarria.devhubteam.com/projects/ai-local-hub), an AI chat that runs entirely on my own machines; and **Momentum Notes**, a notes app that works offline, in development with ASP.NET Core and .NET MAUI
- 🎓 **Studying:** MSc in Artificial Intelligence at VIU. My thesis, [**Uncertainty Estimation**](https://github.com/08edu02/uncertainty-estimation-tfm), compares five uncertainty methods in credit risk and medical imaging, and is developed in a public repository
- 🌱 **Open source:** contributions to [Lemonade](https://github.com/lemonade-sdk/lemonade) and [PrimeVue](https://github.com/primefaces/primevue)
- 🗣️ **Languages:** Spanish (native) · English (B2, Michigan ECCE)

---

## 📊 Impact in numbers

| | | |
|:--:|:--:|:--:|
| **67%** <br/> less startup JavaScript <br/> *(3,711 KB → 1,226 KB)* | **37,000** <br/> records migrated from DynamoDB to PostgreSQL | **55,000** <br/> references checked in the migration, none broken |
| **29% → 8%** <br/> duplicated code on the server <br/> *(10% → 1% on the web app)* | **21** <br/> AWS Lambda functions unified on pnpm | **39+** <br/> legacy screens migrated from Visual FoxPro to C# |

---

## 🚀 Featured work

### 🧠 [Unelia](https://www.unelia.com/) — AI-powered SaaS CRM &nbsp;`In production`
*Pointer Legal · Jan 2026 – Present · Full Stack*

A CRM that centralizes emails, calls, documents, calendar and WhatsApp for law firms, advisory firms and agencies, and lets AI assistants query and act on that context through **MCP and API**. [Open the app](https://app.unelia.com/).

**My contributions**
- 💬 **WhatsApp module** using WhatsApp Coexistence: users connect their WhatsApp Business number, import their history, and send and reply in real time with a WhatsApp Web-like experience (stickers, audio, files, contacts). Built on **two AWS Lambda functions and WebSockets**.
- 🗄️ **Database migration** from DynamoDB to PostgreSQL with a custom Python ETL (37,000 records into 35 relational tables) and a **hybrid architecture**: PostgreSQL + JSONB for transactions, DynamoDB for log traceability.
- ⚡ **Frontend performance:** lazy-loaded routing cut the startup JavaScript by 67%; refactored monolithic Vue components into reusable modules.
- 🤖 **AI & MCP:** improved the AI engine's context handling and prompts; added API Key authentication and MCP server integration.
- 🔌 **Integrations:** Stripe payments, Nylas (email/calendar sync), and multilingual support in five languages.
- ✅ **Quality:** 23,000+ Vitest tests and around 800 browser journeys with Playwright, SonarQube on a self-hosted server, and AI-ready project docs (`AGENTS.md`, `CLAUDE.md`).

`Vue.js` `PrimeVue` `Node.js` `TypeScript` `PostgreSQL` `DynamoDB` `AWS Lambda` `WebSockets` `WhatsApp Business Platform` `MCP`

### ⚽ [LSA Academy — Tournament & registration platform](https://inscripciones.lsa.cat/) &nbsp;`In production`
*Pointer Legal · Sep – Oct 2026 · Frontend*

Platform for managing youth football tournaments and player registrations in Catalonia. I built the **frontend of the logged-in user area** (the public landing is not my work), designing a modular, reusable Vue component architecture from day one, on **Nuxt + Vuetify** with a **Django** backend.

### 🏦 Enterprise legacy system migration &nbsp;`Financial institution · Confidential client`
*Accenti · Aug 2023 – Jun 2024, and again Apr – Jun 2025 · Joined as an intern, then hired full-time*

Part of the team that migrated a financial institution's legacy **Visual FoxPro** system to a modern **C# (Windows Forms)** architecture: 39+ operational screens, complex RDLC reports and business logic on SQL Server. The system is in production and used daily. I joined the project as an intern in August 2023, was hired after proving myself, and was recognized as a **Top 5 developer** of the project. In 2025 I worked on the same system again, stabilizing it and fixing 33+ complex interfaces.

---

## 🖥️ Desktop & cross-platform experience

Most of my career started on the desktop, and I still build for it.

| Project | What I did | Stack |
|---|---|---|
| **Enterprise legacy migration** <br/> *Accenti, 2023–2024* | Migrated a Visual FoxPro system to C# with 39+ screens, RDLC reports and SQL Server business logic | C#, Windows Forms, RDLC, SQL Server |
| **Enterprise system maintenance** <br/> *Accenti, 2025 (same system)* | Stabilized the same N-tier system and fixed or optimized 33+ complex interfaces in the Logistics, Cash Register and Reports modules | C#, Windows Forms, SQL Server, Visual FoxPro |
| **SPLAFT risk-analysis platform** <br/> *Servisoluciones, 2023 internship* | Led a team of interns building an anti-money-laundering platform from scratch, with an automated risk engine and dynamic PDF/Excel reports | C# .NET, Windows Forms, SQL Server, QuestPDF |
| **Momentum PDF** <br/> *Personal project* | Cross-platform client with Blazor Hybrid, targeting Windows, macOS, Android and iOS | .NET MAUI, Blazor |

---

## 🧪 Personal projects & research

### 📄 [Momentum PDF](https://momentumpdf.com) — privacy-first PDF toolkit &nbsp;`Live · Merge & Compress`

PDF tools for the web and as native apps. **Documents are processed on your device and are never uploaded to a server**; the backend only manages user accounts. The source code is in private repositories.

| Feature | Status |
|---|---|
| **Merge PDFs:** multiple files, drag to reorder, include or hide each one, live preview | ✅ Live, no account needed |
| **Compress PDFs:** three levels, powered by a custom engine | ✅ Live, no account needed |
| **Accounts:** sign-up, email confirmation, password recovery, profile and account deletion | ✅ Live |
| **Admin panel:** accounts, statistics and action log | ✅ Live, admins only |
| **Split PDFs** | 🚧 In progress |

The interface is available in **Spanish, English, Catalan, Portuguese and Italian**. The web app is installable as a PWA, and the codebase also targets Windows 10+, macOS 14+, Android 7+ and iOS 15+ (the web version is the one currently published).

<details>
<summary><b>🔧 Architecture and tech stack</b></summary>

<br/>

**Client** (.NET 11, Blazor WebAssembly and .NET MAUI / Blazor Hybrid)
- A **custom compression engine written in Rust and compiled to WebAssembly**, so compression runs fully in the browser
- PdfPig for merging, pdf.js for thumbnails and the Android viewer
- Tailwind CSS 4 for styling

**API** (REST, C++17 with [Drogon](https://github.com/drogonframework/drogon))
- PostgreSQL 18, short-lived **JWT** sessions with rotating refresh tokens (one per device; `HttpOnly` cookie option on the web) and **Argon2id** password hashing
- Request validation and rate limiting on public routes; transactional email with Resend
- CMake and vcpkg builds; deployed with Docker, GitHub Actions, Nginx and Cloudflare Tunnel

</details>

### 🏠 [AI Local Hub](https://carlos-chavarria.devhubteam.com/projects/ai-local-hub) — an AI chat that runs entirely on my own machines &nbsp;`Private code`

It splits the work between a desktop PC with an **RTX 3090** and a laptop with an **NPU**, answers from my documents, and understands images and voice. **The models, the documents and the history all live on my machines**, and when the PC is off I can keep chatting on the laptop. The source code is in a private repository; the [case study](https://carlos-chavarria.devhubteam.com/projects/ai-local-hub) has the details and screenshots.

- 🧭 **Custom router:** picks the model and the machine with explainable rules, and moves on to the next one if the first does not start answering within 3 seconds
- 📚 **My own documents:** searches them by meaning and cites the page, also offline for the ones I choose; a vision model reads the scanned PDFs
- 🔐 **Tools with permission:** the model can use tools, but always asks before changing any data
- 🔄 **Local mode:** without the PC, everything is stored in SQLite on the laptop and syncs with PostgreSQL later
- ⚡ **Speed:** more than 70 tokens per second with a 14B model on the RTX 3090, and around 9 on the laptop's NPU
- ✅ **Quality:** 1,500+ automated tests, full user journeys in a real browser, strict TypeScript and checks on every change with GitHub Actions

<details>
<summary><b>🔧 Architecture and tech stack</b></summary>

<br/>

**Agent on each machine** (Node.js, Fastify, SQLite)
- Measures the hardware and talks to the local engines, **Ollama** and **Lemonade**, through one shared interface
- Transcribes voice with **Whisper** on the machine itself

**Central server** (NestJS, Prisma, PostgreSQL)
- Gathers the available models and applies the chosen policy: performance, efficiency, balanced or extended context
- Splits the documents into fragments and searches them with **Qdrant**

**Web app** (Vue 3, TypeScript, Tailwind CSS 4)
- Light and dark themes, adapted to mobile
- Talks to the laptop's agent when the PC is not available

Requests between machines are signed with **HMAC-SHA256**, and the contracts between the three applications are shared and validated with **Zod**.

</details>

This project also led me to contribute to [Lemonade](https://github.com/lemonade-sdk/lemonade), the engine that runs the models on the laptop's NPU ([PR #4192](https://github.com/lemonade-sdk/lemonade/pull/4192)).

### 📝 Momentum Notes — notes that work offline and sync across devices &nbsp;`In development`

A notes app with web and native clients. The API is built with **ASP.NET Core** (.NET 11), **Entity Framework Core** and PostgreSQL, and the clients with **Blazor WebAssembly** and **.NET MAUI**. The API already has accounts with two-factor authentication, an OpenAPI contract and 200+ automated tests with xUnit. The source code is in private repositories.

### 🔬 [Master's thesis: Uncertainty Estimation](https://github.com/08edu02/uncertainty-estimation-tfm) &nbsp;`Research · In progress`

*Calibration, error detection and abstention: a comparison of five uncertainty methods.* My MSc in Artificial Intelligence thesis at VIU, developed in the open.

A classifier gives a probability along with its prediction, but that confidence does not always reflect reality. This project compares **five uncertainty-estimation methods** under the same experimental protocol, data splits and metrics, in two independent classification scenarios: **tabular credit-risk data** and **medical images**. It measures:
- how well **calibrated** each method's confidence is,
- whether its uncertainty can **detect errors**, and
- how much the error drops when the model **abstains** on the most uncertain cases, and what coverage is lost.

<details>
<summary><b>🔬 Methods, models and data</b></summary>

<br/>

| Method | Idea in one line |
|---|---|
| **Softmax** (baseline) | Uses the model's maximum predicted probability directly |
| **Temperature scaling** | Rescales logits with a single parameter fitted on validation data; fixes overconfidence without changing the predicted class |
| **MC Dropout** | Keeps dropout active at prediction time and measures the spread across several passes |
| **Deep Ensembles** | Trains several models with different seeds and measures their disagreement |
| **Conformal prediction** (split) | Returns a set of plausible classes with a coverage guarantee under exchangeability; marginal and class-conditional (Mondrian) variants |

**Base models** (same architecture and tuning budget within each scenario): an MLP and a logistic-regression baseline for tabular data, and a small CNN trained from scratch at 28×28 for images.

**Data** (each scenario is evaluated separately):
- Tabular: UCI *Default of Credit Card Clients*, 30,000 clients, 23 features, binary default prediction.
- Medical imaging: PneumoniaMNIST (MedMNIST v2), 5,856 chest X-rays at 28×28, binary normal/pneumonia.

Only public datasets (CC BY 4.0) are used. The repository ships code only (MIT) and downloads the data with a single command.

</details>

The pipeline (training, evaluation, tables and figures, with 5 random seeds) is fully reproducible and regenerated with a single command. Milestone 2 is delivered and milestone 3 is in preparation. The repository documentation is in Spanish.

---

## 🛠️ Tech stack

**Frontend**
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![Nuxt](https://img.shields.io/badge/Nuxt-00DC82?style=for-the-badge&logo=nuxtdotjs&logoColor=white)
![PrimeVue](https://img.shields.io/badge/PrimeVue-41B883?style=for-the-badge)
![Vuetify](https://img.shields.io/badge/Vuetify-1867C0?style=for-the-badge&logo=vuetify&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=for-the-badge&logo=blazor&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Sass](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)

**Backend & Data**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Entity Framework Core](https://img.shields.io/badge/Entity%20Framework%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)

**Desktop & Cross-platform**
![.NET](https://img.shields.io/badge/.NET%20%2F%20C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![.NET MAUI](https://img.shields.io/badge/.NET%20MAUI-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows%20Forms-0078D4?style=for-the-badge)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=for-the-badge&logo=webassembly&logoColor=white)

**Cloud, DevOps & Quality**
![AWS](https://img.shields.io/badge/AWS%20Lambda%20%7C%20S3-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqubeserver&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)

**AI**
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Lemonade SDK](https://img.shields.io/badge/Lemonade%20SDK-6E40C9?style=for-the-badge)
![Prompt Engineering](https://img.shields.io/badge/Prompt%20Engineering-6E40C9?style=for-the-badge)
![Uncertainty Estimation](https://img.shields.io/badge/Uncertainty%20Estimation-6E40C9?style=for-the-badge)
![Conformal Prediction](https://img.shields.io/badge/Conformal%20Prediction-6E40C9?style=for-the-badge)

---

## 🌍 Open source

| Project | Contribution | Status |
|---|---|---|
| [**Lemonade**](https://github.com/lemonade-sdk/lemonade) <br/> *Local AI server with AMD GPU/NPU acceleration* | [PR #4192](https://github.com/lemonade-sdk/lemonade/pull/4192): fixes the health endpoint reporting `device: npu` for every `ryzenai-llm` model; it now reports the device each model variant actually uses. C++, with unit tests and hardware validation. | 🟡 Under review |
| [**PrimeVue**](https://github.com/primefaces/primevue) | Reported a Popover/MultiSelect positioning bug ([#8468](https://github.com/primefaces/primevue/issues/8468)); maintainers confirmed the cause and announced a fix. | 🟢 Confirmed |

---

## 📈 GitHub activity

> [!NOTE]
> The contributions include my private repositories, but the language chart only reads PUBLIC ones.
> Most of my professional work lives in private repos and outside GitHub (Azure DevOps), and Momentum PDF is private too, so that chart shows only a small part of what I use.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/08edu02/08edu02/main/profile/streak-dark.svg" />
  <img height="165" src="https://raw.githubusercontent.com/08edu02/08edu02/main/profile/streak-light.svg" alt="Contributions: total, current streak and longest streak" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/08edu02/08edu02/main/profile/languages-dark.svg" />
  <img height="165" src="https://raw.githubusercontent.com/08edu02/08edu02/main/profile/languages-light.svg" alt="Most used languages in my public repositories" />
</picture>

</div>

---

## 🎓 Education & community

- 🎓 **MSc in Artificial Intelligence**, Universidad Internacional de Valencia (VIU), 2026–2027 *(in progress)*. Thesis: [Uncertainty Estimation](https://github.com/08edu02/uncertainty-estimation-tfm), open repository
- 🎓 **Specialization Diploma in Application Development with Artificial Intelligence**, Pontificia Universidad Católica del Perú (PUCP), 2025 (216 h)
- 🎓 **BSc in Computer Systems Engineering**, Universidad Privada del Norte: graduated with the professional title, **Top 10% of class**, weighted average 18/20
- 📜 **Software Architecture in .NET 10**, specialization program, Galaxy Training, 2026 (102 h): Layered, Hexagonal and Clean Architecture, with DDD and CQRS. Short course projects: [MediFlow.Clean](https://github.com/08edu02/MediFlow.Clean), [MediFlow.Layered](https://github.com/08edu02/MediFlow.Layered) and [HexagonalApp](https://github.com/08edu02/HexagonalApp)
- 📜 **.NET 9 Web Developer**, specialization program, Galaxy Training, 2025 (102 h), with a Certificate of Excellence
- 🧑‍🏫 **Volunteer Python mentor** in *Pylatino*, the Spanish-language edition of Stanford's **Code in Place**: taught data structures, control flow, computational graphics and an introduction to AI

---

## 🤝 Let's connect

I'm open to conversations about full stack, cloud, desktop and AI-integration work.

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-carlos--chavarria.devhubteam.com-0A0A0A?style=flat-square&logo=googlechrome&logoColor=white)](https://carlos-chavarria.devhubteam.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/carlos-chavarria-mujica)
[![Email](https://img.shields.io/badge/Email-Write%20to%20me-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:carloseduardo7366@gmail.com)

</div>
