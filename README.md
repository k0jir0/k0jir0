# k0jir0

I’m a Montreal-based full-stack developer and quality engineer with 13+ years of experience in software testing, development and QA leadership. At Agent Research Company, I lead development of Ambrosia, a platform that helps investors weigh conflicting evidence, check risk limits and document their decisions. I’ve led QA teams of up to 33 testers across AAA games and mobile releases. At Ubisoft, I built C# and PowerShell tools that improved testing efficiency by 200% for Google Stadia releases.

My portfolio includes 13 projects spanning web applications, APIs and AI systems. Across my web, mobile and AI work, I use C#, JavaScript, TypeScript, Python, Rust, Swift, Objective-C, Java and SQL. I build applications and APIs with Next.js, Node.js, Express and FastAPI, using PostgreSQL and SQLite for relational data and Qdrant and ChromaDB for vector search.

My AI work spans context governance, repository analysis, token budgeting, multi-agent orchestration and retrieval-augmented generation (RAG). I build tools that check which sources an agent can use, rank files within a token budget and retrieve passages to support generated answers. I train models with PyTorch and TensorFlow, generate embeddings with SentenceTransformers and monitor predictions for drift.

I build agent workflows with LangChain and LangGraph and run models such as Qwen locally with Ollama and llama.cpp. I use the Model Context Protocol (MCP) to connect agents to tools and OpenAI-compatible APIs to access model providers. I’ve also integrated the arXiv API into research tools that help teams find papers, flag missing citations and track changes to supporting evidence.

I use Git worktrees to isolate proposed code changes and require human approval for sensitive edits. I stream progress to reviewers through Server-Sent Events and use JSONL to record metrics and report histories. My security work includes mapping ITSG-33 controls to tests and audit records and prototyping Windows process isolation with AppContainer and Job Objects.

I automate tests with pytest, Playwright and Selenium and run CI/CD pipelines with Jenkins, GitHub Actions and GitLab CI/CD. I use Docker and Docker Compose to package and run applications, Kubernetes to orchestrate containers, AWS for cloud infrastructure and Prometheus for monitoring.

## Current Focus

- Agentic AI finance market intelligence
- AI context management and repository intelligence
- Governed agent execution and operator-in-the-loop automation
- Local ML training, inference, evaluation, and model registry workflows
- Security evidence, auditability, and compliance-oriented product surfaces
- Retrieval, vector search, and long-context software understanding

## McGillSoftware Project Map

| Project | Area | What It Is |
| --- | --- | --- |
| **Ambrosia** | Finance AI | Agentic AI finance platform. |
| **Apollo Context Management** | AI context governance | Enterprise context infrastructure for ownership, access, freshness, grounding, token packing, and preflight validation before an agent or model uses source material. |
| **Arachne** | Agent fabric | Private control plane for registering AI workers, routing tenant-scoped tasks, recording event streams, and preserving artifacts for auditability. |
| **Artemis** | Research governance | Research-library and project-grounding system for turning evidence into governed work items, source validation, and drift reports. |
| **Ghost** | ML platform | Local-first ML training, evaluation, registry, inference, MCP tooling, and autonomous training-agent workflows across PyTorch and TensorFlow backends. |
| **Helios** | Security platform | Full-stack security assurance platform covering access control, audit logs, encrypted data, browser testing, threat workflows, SBOMs, CI security gates, and ITSG-33-style evidence. |
| **Hephaestus** | AI engineering workflow | Local-first AI engineering control plane with SQLite-backed tickets, policy-gated execution, durable attempts, board projection, REST/SSE surfaces, and replayable evidence. |
| **Hydra** | Agentic stack | Production-oriented LLM workflow stack with model routing, multi-agent orchestration, RAG, policy-bounded tools, Qdrant memory, and Prometheus metrics. |
| **Newsfeed** | Global news | Interactive world map for exploring headlines by location, comparing coverage across a 100-source directory, and reading news in 12 languages. |
| **Reach** | Repository intelligence | Long-context repo snapshot and prompt-pack system that budgets source context, captures dependency signals, and can query local or OpenAI-compatible model endpoints. |
| **Shield** | AI Security | Experimental Windows/Rust security controller for application admission and contained AI workflows, using native isolation, broker-held credentials, scoped task permissions, and separate publication approvals. |
| **Spider** | Agentic AI CLI | Local-first tool-using AI agent with LangChain/LangGraph orchestration, local Qwen inference, bounded workspace tools, persistent SQLite sessions, and tool audit trails. |
| **Sword** | AI systems learning | Learning-first AI systems stack that combines RAG, FastAPI serving, ML workflows, authentication, rate limiting, metrics, and repeatable tests. |

## How I Work

I design systems to be inspectable, explainable, and operationally explicit. Across these projects, that means local-first execution, well-defined state, reproducible validation, clear operator interfaces, and documentation that allows another engineer to trace the system’s architecture, behavior, and key design decisions without relying on implicit knowledge.
