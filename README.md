# María Liliana Jiménez M
> *"Building the future of startups through AI-powered solutions and flawless user experiences."*
---

## 🚀 About Me

I am a **Senior Software Engineer** with **10+ years of experience** designing end-to-end software systems—now focused on **Agentic AI**.
- 🤖 **Agentic AI & Orchestration:** Building stateful, reliable autonomous agents with **Python, LangGraph, LangChain, Microsoft Azure AI Foundry, FastMCP, Pydantic v2**, and **Supabase (`pgvector`)**.
- 🧠 **RAG & Hybrid Architectures:** Integrating generative AI, vector databases, and hybrid local/cloud inference (**Ollama / LM Studio** + commercial APIs) to balance latency, privacy, and cost.
- 📱 **Mobile & Cross-Platform Seniority (6+ yrs):** Architecting production apps in **Flutter & Dart** (Clean Architecture, BLoC/Cubit) for iOS, Android, Web, and Desktop.
- 🏢 **Enterprise & Cloud Foundations:** Experience spanning custom desktop software and **ERP integrations via ODBC over distributed databases** (2 yrs) to modern serverless architectures (**Supabase, Firebase, Google Cloud**).
Currently focused on leading the architecture of AI-driven products and scaling SaaS solutions.

---
## ⚡ Featured Agentic Projects

### 1. Autonomous Agentic Pipeline Visualizer
![Live Demo](https://img.shields.io/badge/LIVE_DEMO-GITHUB_PAGES-00C896?style=for-the-badge) ![LangGraph](https://img.shields.io/badge/LANGGRAPH-STATE_MACHINE-1D4ED8?style=for-the-badge) ![Ollama](https://img.shields.io/badge/LOCAL_SERVING-OLLAMA_(METAL_GPU)-7C3AED?style=for-the-badge) ![Supabase](https://img.shields.io/badge/IDEMPOTENT_SINK-SUPABASE-22C55E?style=for-the-badge)

> **[🚀 Explore Interactive Live Demo](https://liliana99.github.io/agentic-pipeline-visualizer/)** | **[📂 View Repository Code](https://github.com/Liliana99/agentic-pipeline-visualizer)**

- **State-Driven Orchestration:** FSM architecture built with **LangGraph** for asynchronous ingestion, dynamic routing, and self-correction loops.
- **Zero-Marginal-Cost Local Inference:** Local serving via **Ollama** (`llama3.2` + `minicpm-v`) on unified GPU for structured extraction with no proprietary API overhead.
- **Deterministic Guardrails & Idempotency:** Strict **Pydantic** schema contracts and content-fingerprinting deduplication before committing to **Supabase**.

### 2. [Azure Foundry IT Support Agent](https://github.com/Liliana99/azure-foundry-it-support-agent)
- Enterprise-managed IT support agent built with **Microsoft Azure AI Foundry**, Python SDK (`AIProjectClient`), **File Search** (`IT_Policy.txt`), and **Code Interpreter** (`system_performance.csv`).
- Authenticated with `InteractiveBrowserCredential` (no hardcoded keys) and validated against both use cases and edge cases.

### 3. PisoMatch (`pisomatch.com`) — Hybrid Agentic Platform
- Real-estate discovery platform combining local/cloud LLM calls, **LangGraph**, **Supabase**, and automated alerts.

### 4. SecurOps Agent
- Autonomous operational agent built with **Python, LangGraph** (`interrupt()` checkpointing), **FastAPI** webhooks, **Supabase**, and custom **`FastMCP`** servers.

---

## 🏆 Featured Product: PisoMatch — Agentic Real Estate Discovery Platform

> **Live B2C/B2B platform orchestrating multi-agent property discovery, smart matching algorithms, and structured ingestion for real-world users.**

[![Live Platform](https://img.shields.io/badge/Production-pisomatch.com-success?style=flat&logo=googlechrome&logoColor=white)](https://www.pisomatch.com/)
[![LangGraph](https://img.shields.io/badge/Orchestration-LangGraph-1C3C3C)](#)
[![Python](https://img.shields.io/badge/Backend-Python%203.11+-3776AB?logo=python&logoColor=white)](#)
[![Pydantic](https://img.shields.io/badge/Validation-Pydantic%20v2-red)](#)
[![Supabase](https://img.shields.io/badge/Database-PostgreSQL%20%2F%20pgvector-4169E1?logo=postgresql&logoColor=white)](#)

[ 🌐 Visit pisomatch.com ](https://www.pisomatch.com/) · *(Core codebase is private / proprietary product)*

* **Production Agentic Workflows:** Diseñado con grafos de estado cíclicos en **LangGraph** (`StateGraph`), permitiendo a los agentes razonar sobre preferencias complejas de los usuarios, coordinar búsquedas multi-etapa y ejecutar bucles de refinamiento y autocorrección.
* **Hybrid RAG & Semantic Filtering:** Motor de emparejamiento que combina búsqueda vectorial densa (`pgvector` / embeddings) con prefiltrado determinista sobre PostgreSQL (restricciones de precio, zonas, perfil de convivencia) para garantizar recomendaciones precisas sin alucinaciones.
* **Deterministic Schemas & Reliability:** Validación estricta con Pydantic v2 en cada nodo del grafo, asegurando consistencia de datos entre el modelo de lenguaje, la base de datos y la interfaz de usuario.
* **Human-in-the-Loop & State Persistence:** Arquitectura tolerante a fallos con persistencia de sesiones y puntos de confirmación antes de desencadenar acciones críticas o notificaciones.
---

## 🧠 Tech Stack

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](#)
[![LangGraph](https://img.shields.io/badge/Agentic-LangGraph-1C3C3C)](#)
[![Flutter](https://img.shields.io/badge/Client-Flutter-02569B?logo=flutter&logoColor=white)](#)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%20%2F%20pgvector-4169E1?logo=postgresql&logoColor=white)](#)
[![Supabase](https://img.shields.io/badge/Backend-Supabase-3ECF8E?logo=supabase&logoColor=white)](#)

#### AI & Agentic Systems
* **Frameworks & Orchestration:** LangGraph (StateGraph, cyclic workflows, checkpoints), LangChain, ReAct pattern
* **RAG & Knowledge Retrieval:** Dense embeddings, semantic search, hybrid retrieval, hallucination mitigation
* **Models & Integration:** OpenAI, Anthropic, Gemini APIs, local LLM serving
* **Deterministic Guardrails:** Pydantic validation, structured JSON outputs, Human-in-the-Loop (HITL) checkpoints

#### Backend, Data & Architecture
* **Language & Core:** Python (asyncio, FastAPI, Pytest)
* **Databases & Vector Storage:** PostgreSQL, pgvector, Supabase, Vector DBs
* **Serverless & Edge:** Deno / TypeScript (Edge Functions), REST APIs, webhooks
* **Engineering Standards:** Clean Architecture, SOLID principles, idempotent event handling

#### Client & Cross-Platform (Mobile & Web)
* **Core Framework:** Flutter & Dart (Production apps published on App Store)
* **Architecture & State:** Clean Architecture, BLoC / Provider, responsive UI
* **Design Systems:** Material 3, UI/UX implementation, cross-platform deployment
---

## 📊 GitHub Analytics
![Metrics](https://raw.githubusercontent.com/Liliana99/Liliana99/main/github-metrics.svg?v=202)

## 📈 GitHub Activity Graph

![Liliana's GitHub activity graph](https://github-readme-activity-graph.vercel.app/graph?username=Liliana99&theme=tokyo-night)

---

## 🏆 Achievements & Projects

- 🏢 **SocialTwinX:** Mobile application successfully published on the Apple App Store.
- 💼 **Factuveri:** B2B SaaS web platform for business and billing management.
- 🥇 Active participant in DEV Community challenges 
- 🌐 **Portfolio:** [marialijideveloper-web.web.app/en](https://marialijideveloper-web.web.app/en)
- 🚀 Focused on high-performance Flutter and frontend experiences
 <p align="left">
  <a href="https://dev.to/liliana99" target="_blank">
    <img src="https://media2.dev.to/dynamic/image/width=192,height=,fit=scale-down,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Fbadge%2Fbadge_image%2F280%2FWriting_Streak_Badges-05.png" width="140" alt="DEV Community Badge" />
  </a>
  &nbsp;&nbsp;
  <a href="https://dev.to/liliana99" target="_blank">
    <img src="https://media2.dev.to/dynamic/image/width=192,height=,fit=scale-down,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Fbadge%2Fbadge_image%2F75%2FVersion2-05.png" width="140" alt="DEV Community Badge" />
  </a>
</p>

## 🔭 What I'm Working On

- Advanced Flutter Web experiences  
- AI-powered frontend features  
- High-performance UI systems  
- Portfolio & product experiments  

---

## 🌐 Connect With Me
- ✈️ Telegram: [@lilidev23](https://t.me/lilidev23)
- 🌐 **Portfolio:** [marialijideveloper-web.web.app/en](https://marialijideveloper-web.web.app/en)
- 💼 LinkedIn: https://www.linkedin.com/in/marialilianajimenezm-ia-rag-apps/ 
- 📧 Email: marialiji@gmail.com

---

⭐️ From [Liliana99](https://github.com/Liliana99)
