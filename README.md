# Multi-Agent Deal Desk Orchestrator

A LangGraph-based multi-agent orchestration platform that simulates an AI-powered Deal Desk: summarizing contracts, assessing risk, suggesting pricing, and recommending approval paths.

## Features

- DAG-based workflow using LangGraph for multi-agent orchestration
- Parent workflow that can spawn high-risk sub-workflows
- Parallel execution of summarizer, risk, and pricing agents
- Step-level checkpoints and deterministic replay
- REST API (FastAPI) to trigger workflows and inspect status
- JSON-based workflow definitions for easy reconfiguration

## Tech Stack

- Python, FastAPI
- LangGraph / LangChain
- Pydantic
- uvicorn

## Getting Started

```bash
pip install -r requirements.txt
uvicorn src.services.api:app --reload
```

## Usage
- POST /workflows/deal with a contract JSON
- View workflow state and agent outputs via /workflows/{id}
- Use docs/architecture.md for design details

## Demo Scenario
- Send a sample contract from examples/sample_contract.json.
- Show the workflow graph: main deal flow + subflow for high-risk.
- Demonstrate replaying a workflow from a checkpoint.

## Roadmap
- Add persistence layer (DB / Redis)
- Add authentication and multi-tenant support

multi-agent-deal-desk-orchestrator/
├─ src/
│  ├─ agents/
│  │  ├─ summarizer_agent.py
│  │  ├─ risk_agent.py
│  │  ├─ pricing_agent.py
│  │  └─ approval_agent.py
│  ├─ workflows/
│  │  ├─ deal_workflow_graph.py
│  │  └─ subflows/
│  │     └─ high_risk_review_graph.py
│  ├─ services/
│  │  ├─ api.py              # FastAPI entrypoint
│  │  └─ orchestrator.py     # LangGraph orchestration logic
│  ├─ models/
│  │  └─ schemas.py          # Pydantic models
│  └─ config/
│     └─ settings.py
├─ tests/
│  ├─ test_workflows.py
│  └─ test_agents.py
├─ examples/
│  └─ sample_contract.json
├─ docs/
│  ├─ architecture.md
│  └─ sequence-diagrams.md
├─ scripts/
│  └─ run_local.sh
├─ README.md
├─ requirements.txt
└─ pyproject.toml
