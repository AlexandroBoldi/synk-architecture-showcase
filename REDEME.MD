\# SYNK Enterprise: Industrial-Grade RAG Architecture



!\[Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge\&logo=python\&logoColor=white)

!\[Docker](https://img.shields.io/badge/Docker-Microservices-2496ED?style=for-the-badge\&logo=docker\&logoColor=white)

!\[Redis](https://img.shields.io/badge/Redis-Async\_Queue-DC382D?style=for-the-badge\&logo=redis\&logoColor=white)

!\[Status](https://img.shields.io/badge/Status-Architecture\_Showcase-red?style=for-the-badge)



> \*\*⚠️ ARCHITECTURE SHOWCASE:\*\* This repository contains the \*\*infrastructure configuration and architectural documentation\*\* of the SYNK Project. The core source code (`src/`) is proprietary. Access to the full codebase can be granted to recruiters for technical auditing upon request.



\## 🚀 Executive Summary



\*\*SYNK\*\* is a self-hosted AI platform designed to bridge the gap between Unstructured Data (PDFs, Engineering Standards) and Actionable Intelligence in high-compliance environments.



Unlike simple "Chat with PDF" wrappers, SYNK was architected with a \*\*"Zero Trust"\*\* and \*\*"Industrial Reliability"\*\* mindset. It leverages a microservices architecture to ensure data sovereignty, granular access control, and precise citation, solving the "Black Box" problem of public LLMs.



\*\*Key Differentials:\*\*

\* \*\*Iron Dome Security:\*\* Integrated PII sanitization (Presidio) removes sensitive data \*before\* vectorization, maintaining compliance (LGPD/GDPR).

\* \*\*Hybrid Search Engine:\*\* Combines Dense Vectors (Semantic) with Sparse Vectors (Keyword) + Cross-Encoder Re-ranking for engineering-grade precision.

\* \*\*Resilient Ingestion:\*\* Uses Redis queues to process massive engineering documents (500MB+) via page-wise chunking without memory spikes.



---



\## ⚠️ Scope \& Non-Goals



To align technical expectations, it is important to define what this project is \*\*NOT\*\*:

\* ❌ \*\*Not a Commercial SaaS:\*\* This is a portfolio demonstration of systems engineering.

\* ❌ \*\*Not a ChatGPT Wrapper:\*\* It does not blindly forward data to OpenAI; it orchestrates a controlled RAG pipeline.

\* ❌ \*\*Not optimized for Consumer Latency:\*\* It prioritizes \*\*correctness and auditability\*\* over millisecond chat speed.



---



\## 🏗️ Architecture Overview



The system is orchestrated via Docker Compose, ensuring reproducible deployments in air-gapped or VPC environments.



```mermaid

graph TD

&nbsp;   User\[User / Client] -->|HTTPS/443| Nginx\[Nginx Gateway]

&nbsp;   

&nbsp;   subgraph "Secure VPC / Docker Network"

&nbsp;       Nginx -->|Static Assets| Frontend\[React + Vite]

&nbsp;       Nginx -->|/api Proxy| API\[Python Flask API]

&nbsp;       

&nbsp;       API -->|Metadata \& Auth| Postgres\[PostgreSQL v15]

&nbsp;       API -->|Async Tasks| Redis\[Redis Queue]

&nbsp;       

&nbsp;       Redis -->|Consume Tasks| Worker\[Python AI Worker]

&nbsp;       

&nbsp;       Worker -->|Vector Search| Qdrant\[Qdrant DB]

&nbsp;       Worker -->|File Storage| MinIO\[MinIO Object Storage]

&nbsp;       Worker -->|Inference| LLM\[Google Gemini / Ollama]

&nbsp;   end





Service         Tech Stack                 Responsibility

Gateway         Nginx                      Reverse proxy, SSL termination, and rate limiting.

Brain API       Flask, Gunicorn            RESTful endpoints, JWT Authentication (RS256), Session Management.

Worker          Python, Celery/Redis       The Heavy Lifter. Handles OCR, PII Sanitization, and Embedding generation asynchronously.

Memory          Qdrant                     Vector Database storing high-dimensional embeddings for semantic search.

Storage         MinIO                      S3-compatible object storage for raw engineering documents.





🛠️ Technical Deep Dive \& Resilience

1\. The "Iron Dome" Ingestion Pipeline

Engineering documents often contain sensitive data. SYNK ensures privacy by design:



Streamed Extraction: Large files are processed in chunks to keep RAM usage stable (O(1) memory complexity relative to file size).



Sanitization: Microsoft Presidio detects PII (Names, IDs). Note: Reversible metadata mapping is used where contextual traceability is legally required.



Vectorization: Google Gemini Embeddings (models/text-embedding-004) with auto-retry logic for network resilience.



2\. Surgical Retrieval (RAG)

To avoid "AI Hallucinations" in critical contexts:



Hybrid Search: Queries both semantic meaning and exact keywords (essential for part numbers like 'FGM-160').



Re-Ranking: A Cross-Encoder model acts as a "Judge", scoring the top 50 results and discarding irrelevant chunks before the LLM sees them.



Strict Prompting: The LLM is instructed to answer only based on the provided context and must cite sources (e.g., \[Doc: ISO-10012.pdf | Page 4]).



3\. Failure Modes Considered

Ingestion Failure: If a file fails to process (e.g., corrupted PDF), the error is isolated, logged in Postgres, and does not crash the worker queue.



LLM Downtime: If the external API is unreachable, the system degrades gracefully to "Search Only" mode, returning raw document snippets without generation.



Vector Desync: Explicit hooks ensure that deleting a file from MinIO also purges its vectors from Qdrant to prevent "ghost" references.



💻 How to Run (Infrastructure Only)

Since the source code is proprietary, you can spin up the infrastructure skeleton to verify the orchestration logic.



Clone the Repository



Bash

git clone \[https://github.com/YOUR\_USER/synk-architecture.git](https://github.com/YOUR\_USER/synk-architecture.git)

cd synk-architecture

Launch Stack



Bash

docker-compose up -d --build

Verify Services



MinIO Console: http://localhost:9001



Qdrant Dashboard: http://localhost:6333/dashboard



Grafana Monitoring: http://localhost:3000



🛡️ Author \& Contact

Alexandro Boldi AI Systems Architect | Industrial Automation Engineer



Developed with a focus on reliability, combining 20 years of experience in critical industrial systems with modern software engineering.



Focus: RAG Correctness, AI Governance, Mission-Critical Software.



Open to: Senior AI Engineer, Python Backend, \& Automation Lead roles.



© 2026 Alexandro Boldi. All Rights Reserved. Proprietary Architecture.

