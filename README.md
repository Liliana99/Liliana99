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
### ⚡ Featured Agentic Architecture: Autonomous Pipeline Visualizer

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-cyan?style=for-the-badge&logo=react)](https://liliana99.github.io/agentic-pipeline-visualizer/)
[![Framework](https://img.shields.io/badge/LangGraph-State_Machine-blue?style=for-the-badge)](https://github.com/Liliana99/agentic-pipeline-visualizer)
[![Inference](https://img.shields.io/badge/Local_Serving-Ollama_(Metal_GPU)-purple?style=for-the-badge)](https://github.com/Liliana99/agentic-pipeline-visualizer)
[![Persistence](https://img.shields.io/badge/Idempotent_Sink-Supabase-emerald?style=for-the-badge)](https://github.com/Liliana99/agentic-pipeline-visualizer)

> **[🚀 Explore Interactive Live Demo](https://liliana99.github.io/agentic-pipeline-visualizer/)** | **[📂 View Repository Code](https://github.com/Liliana99/agentic-pipeline-visualizer)**

* **State-Driven Agentic Orchestration:** Finite State Machine (FSM) architecture engineered with LangGraph for asynchronous ingestion, dynamic routing, and self-correction reflection loops.
* **Zero-Marginal-Cost Local Inference:** High-throughput local serving via Ollama on unified GPU (`llama3.2` + `minicpm-v`) with external NVMe offloading, extracting structured data at scale with $0 proprietary API overhead.
* **Deterministic Guardrails (Pydantic):** Zero-hallucination persistence layer enforcing strict schema contracts and constraint verification before database mutations.
* **Idempotent Event Sink:** Content fingerprinting for cross-session deduplication and ACID-compliant transactional commits into Supabase.

* **Idempotent Event Sink:** Content fingerprinting for cross-session deduplication and ACID-compliant transactional commits into Supabase.

---
* **Orquestación Basada en Estados:** Arquitectura de Máquina de Estados Finita (FSM) con LangGraph para ingesta asíncrona, enrutamiento dinámico y bucles de autocorrección (self-correction loops).
* **Inferencia Local a Coste Cero:** Servida con Ollama en GPU local (`llama3.2` + `minicpm-v`) con pesos en SSD externo para extraer datos estructurados a escala sin facturas de APIs propietarias.
* **Guardrails Deterministas (Pydantic):** Cero alucinaciones en base de datos; auditoría de contratos de esquema antes de persistir.
* **Persistencia Idempotente:** Control de unicidad por fingerprinting y transacciones verificadas en Supabase.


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
