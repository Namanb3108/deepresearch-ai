# DeepResearch AI

**Research deeper. Decide smarter.**

DeepResearch AI is an agentic research intelligence platform designed to investigate complex questions, retrieve credible sources, perform programmatic data analysis, and generate evidence-backed research reports.

Unlike basic LLM-based research tools, DeepResearch focuses on traceability, claim-level verification, persistent agent orchestration, and measurable research quality.

## Core Vision

Build a reliable AI research system that can:

- Break complex research questions into structured sub-tasks.
- Execute parallel research workflows using specialized agents.
- Retrieve and organize information from credible sources.
- Perform numerical analysis using sandboxed Python execution.
- Maintain a structured evidence ledger.
- Verify claims against their supporting sources.
- Detect unsupported claims and contradictory evidence.
- Use human-in-the-loop approval and persistent execution.
- Generate professional reports with traceable citations.

## Key Features

- **Multi-Agent Research:** Parallel research workers coordinated through LangGraph.
- **Human-in-the-Loop:** Review and approve research plans before execution.
- **Evidence Ledger:** Connect individual claims to retrieved sources and evidence excerpts.
- **Claim Verification:** Identify supported, partially supported, contradicted, and unsupported claims.
- **Python-Powered Analysis:** Execute numerical calculations using Pandas and NumPy.
- **Hybrid RAG:** Combine semantic retrieval with PostgreSQL full-text search.
- **Persistent Workflows:** Save checkpoints and resume interrupted research sessions.
- **Observability:** Track token consumption, cost, latency, and agent execution.
- **Research Evaluation:** Benchmark single-agent and multi-agent architectures.
- **Professional Reports:** Generate structured reports with clickable citations.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS, shadcn/ui |
| Backend | Python, FastAPI |
| Orchestration | LangGraph |
| AI Models | Gemini / OpenAI APIs |
| Retrieval | RAG, embeddings, hybrid search |
| Database | PostgreSQL, pgvector |
| Analytics | Pandas, NumPy, Matplotlib |
| Streaming | Server-Sent Events |
| MCP | Model Context Protocol |
| Observability | Langfuse, OpenTelemetry |
| Deployment | Docker, AWS |

## Architecture

The planned research workflow:

1. Research Planner
2. Human Approval
3. Parallel Research Workers
4. Python Data Analyst
5. Evidence Aggregation
6. Independent Fact Checker
7. Conditional Research Feedback Loop
8. Report Writer
9. Persistent Report Storage

## Project Structure

```text
deepresearch-ai/
├── frontend/
├── backend/
├── evals/
├── infrastructure/
├── docs/
├── scripts/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## Development Status

🚧 Currently under active development.

Features and integrations will be documented as they are implemented and tested.

## Engineering Goals

- Evidence-grounded generation.
- Reliable multi-agent orchestration.
- Reproducible analytical execution.
- Transparent research provenance.
- Measurable evaluation.
- Secure and scalable deployment.

## Future Roadmap

- [ ] Project foundation and database setup
- [ ] Research planning engine
- [ ] Parallel agent orchestration
- [ ] Evidence ledger and source retrieval
- [ ] Python analytical execution
- [ ] Claim-level verification
- [ ] Human-in-the-loop workflows
- [ ] Live execution dashboard
- [ ] Research report generation
- [ ] Observability and evaluation benchmarks
- [ ] MCP integrations
- [ ] Production deployment

## License

MIT License.
