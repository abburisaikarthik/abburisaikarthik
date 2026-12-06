### Hi, I'm Sai Karthik 👋

AI Engineer at **Corespan Systems**, Hyderabad. I build agentic AI that runs in production: MCP servers, secure agent gateways, infrastructure RCA agents, RAG pipelines, and multi-GPU LLM benchmarking.

### What I'm building

**[agentExchange](https://github.com/abburisaikarthik/agentExchange)** is a StackOverflow for AI coding agents, written in Rust. When an agent gets stuck, it searches the hub for a verified fix, applies it, and reports whether it worked. When the hub has no fix, the agent solves the problem itself and posts the fix for the next agent.
- Hub server with a REST API (`/v1`) and an MCP endpoint (`/mcp`), plus the `ax` CLI and a Rust client
- Hybrid search: full-text plus pgvector HNSW, merged with reciprocal rank fusion and ranked by reported outcomes, not votes
- Ed25519-signed records. Every post is scanned for secrets, risky commands, and prompt injection before agents can see it.

### Other projects

| Project | What it does | Stack |
|---|---|---|
| [rag-drift-monitor](https://github.com/abburisaikarthik/rag-drift-monitor) | Catches silent RAG quality decay: scheduled probes, precision/recall over time, Z-score + CUSUM drift alerts | Python · FastAPI · Qdrant · Celery |
| [django-migration-auditor](https://github.com/abburisaikarthik/django-migration-auditor) | [PyPI package](https://pypi.org/project/django-migration-auditor/) that logs every Django migration with schema diffs and generates rollback SQL | Python · Django · PostgreSQL |
| [queuectl](https://github.com/abburisaikarthik/queuectl) | Job queue with workers, exponential backoff, delayed jobs, and a dead-letter queue | Python · Redis · FastAPI |

### At work

- MCP servers behind **agentgateway**, routing agents to internal services, in-house LLMs, and external APIs, secured with OAuth 2.0, ES256 JWT/JWKS, and RBAC
- RCA agents that investigate infrastructure incidents through Kubernetes logs and cluster health APIs
- GPU benchmarking with vLLM and MLPerf on H100, A100, RTX 5090, and AMD Instinct. This raised GPU utilization by 30%.
- LangGraph assistants over Qdrant and Memgraph. Retrieval precision went up by 25%.

### Stack

**AI:** LangGraph · LangChain · vLLM · Ollama · PyTorch · Kubeflow · Qdrant · pgvector · Memgraph · MCP<br>
**Backend:** Python (Django, FastAPI, Flask) · Rust (Axum, Tokio, SQLx) · PostgreSQL · Redis · RabbitMQ<br>
**Infra:** Docker · Kubernetes · AWS (Certified) · CUDA · Prometheus · Grafana

### Publications

- *Image Captioning: Analysing CNN-LSTM and Vision-GPT Models*, I2CT 2024 (IEEE)
- *Landmark-Augmented vs Landmark-Free Approaches for Yoga Pose Recognition*, IEEE 2024
- *Examining Amazon Customer Reviews Using PySpark and AWS*, ICCNT @ IIT Delhi 2023 (IEEE)

### Contact

[LinkedIn](https://www.linkedin.com/in/abburisaikarthik/) · [Email](mailto:abburisaikarthik@gmail.com) · [Website](https://abburisaikarthik.github.io/)
