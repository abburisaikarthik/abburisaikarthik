### Hi, I'm Sai Karthik 👋

AI Engineer at **Corespan Systems**, Hyderabad. I build agentic AI that runs in production: MCP servers, secure agent gateways, infrastructure RCA agents, RAG pipelines, and multi-GPU LLM benchmarking. On the side, I trained a small Telugu LLM from scratch.

### Telugu Panchangam LLM

**[telugu-panchangam-llm](https://github.com/abburisaikarthik/telugu-panchangam-llm)** is a 44M-parameter Telugu language model that I wrote and trained from scratch on my laptop (RTX 4050, 6 GB). It answers Panchangam (పంచాంగం) questions in Telugu, English, or Tenglish by calling an exact calculation engine instead of guessing.

<a href="https://github.com/abburisaikarthik/telugu-panchangam-llm"><img src="https://raw.githubusercontent.com/abburisaikarthik/telugu-panchangam-llm/main/docs/chat-screenshot.jpg" alt="The chat page answering Panchangam questions in Telugu, Tenglish and English, with the engine call under each answer" width="640"></a>

- Llama-style decoder in PyTorch (RMSNorm, RoPE, SwiGLU, grouped-query attention, KV cache) and a 16k BPE tokenizer for Telugu, English, and romanized Telugu. Pretrained on 876M tokens in 9 h 45 min.
- Fine-tuned on 40k generated conversations to call a Panchangam engine built on Swiss Ephemeris. It gets 82% of 119 hand-written unseen Panchangam questions fully right; the same base model fine-tuned without the tool gets 17%.
- Served by a standard-library HTTP API with token streaming and a chat page: 0.78 s median answer on CPU, from an 84 MB float16 release.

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

**AI:** LangGraph · LangChain · vLLM · Ollama · PyTorch (LLM pretraining, fine-tuning) · Kubeflow · Qdrant · pgvector · Memgraph · MCP<br>
**Backend:** Python (Django, FastAPI, Flask) · Rust (Axum, Tokio, SQLx) · PostgreSQL · Redis · RabbitMQ<br>
**Infra:** Docker · Kubernetes · AWS (Certified) · CUDA · Prometheus · Grafana

### Publications

- *Image Captioning: Analysing CNN-LSTM and Vision-GPT Models*, I2CT 2024 (IEEE)
- *Landmark-Augmented vs Landmark-Free Approaches for Yoga Pose Recognition*, IEEE 2024
- *Examining Amazon Customer Reviews Using PySpark and AWS*, ICCNT @ IIT Delhi 2023 (IEEE)

### Contact

[LinkedIn](https://www.linkedin.com/in/abburisaikarthik/) · [Email](mailto:abburisaikarthik@gmail.com) · [Website](https://abburisaikarthik.github.io/)
