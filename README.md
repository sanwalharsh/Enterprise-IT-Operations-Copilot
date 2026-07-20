# Enterprise IT Operations Copilot

A ReAct-style reasoning agent that automates enterprise IT incident triage, built with **LangGraph**, **GPT APIs**, and **Retrieval-Augmented Generation (RAG)**.

## Overview

Enterprise IT teams deal with a constant stream of incidents — system failures, SLA breaches, recurring service issues. This copilot triages incoming incidents automatically: it classifies the incident, retrieves relevant historical context, and produces a grounded, evidence-backed recommendation for the next action — reducing reliance on an analyst manually searching past tickets.

## Key Features

- **ReAct-style reasoning agent** built in LangGraph with 4 dedicated reasoning nodes (intake/classification → retrieval → decision → response formatting).
- **6 tool integrations** giving the agent access to incident data, related-ticket lookups, and supporting operational actions during reasoning.
- **Retrieval-Augmented Generation (RAG)** grounds every recommendation in structured operational data instead of relying purely on the model's internal knowledge — reducing unsupported outputs and improving consistency across similar incidents.
- **20+ prompt templates** (structured + few-shot) for retrieval and decision workflows, evaluated against historical incident examples before being promoted to production use.

## Architecture

```
 Incoming Incident
        │
        ▼
 ┌─────────────────┐
 │ Intake /        │  Node 1
 │ Classification  │
 └───────┬─────────┘
         ▼
 ┌─────────────────┐
 │ Retrieval (RAG)  │  Node 2 — pulls related historical
 │                  │  incidents + structured op. data
 └───────┬─────────┘
         ▼
 ┌─────────────────┐
 │ Decision         │  Node 3 — reasons over retrieved
 │                  │  evidence to form a recommendation
 └───────┬─────────┘
         ▼
 ┌─────────────────┐
 │ Response         │  Node 4 — formats grounded,
 │ Formatting       │  cited recommendation for the analyst
 └─────────────────┘
```

Six tool integrations are available to the agent across these nodes (e.g. incident lookup, related-ticket search, and other supporting operational tools).

## Tech Stack

- **Orchestration:** LangGraph
- **LLM:** GPT APIs
- **Grounding:** Retrieval-Augmented Generation (RAG) over structured incident/operational data
- **Prompting:** Structured + few-shot prompt template library (20+ templates)

## Getting Started

> Note: replace the placeholders below with your actual entry point, environment variables, and data source once wired up in your repo.

```bash
git clone https://github.com/<your-username>/enterprise-it-ops-copilot.git
cd enterprise-it-ops-copilot
pip install -r requirements.txt
cp .env.example .env   # add your GPT API key and data source credentials
python run_agent.py --incident-id <id>
```

## Project Structure

```
enterprise-it-ops-copilot/
├── agent/
│   ├── nodes/            # 4 LangGraph reasoning nodes
│   ├── tools/             # 6 tool integrations
│   └── graph.py           # LangGraph agent definition
├── prompts/                # 20+ structured & few-shot templates
├── retrieval/               # RAG pipeline over incident data
├── eval/                    # Evaluation against historical incidents
└── README.md
```

## Prompting & Evaluation

Each prompt template is version-tracked and evaluated against a fixed set of historical incident examples before being promoted into the live template set, so changes to prompts don't silently regress triage quality.

## Grounding Approach

Every recommendation the agent produces is required to cite at least one retrieved incident record or operational data point. This RAG-first design is the primary lever used to reduce unsupported model outputs and keep recommendations consistent across similar incidents.

## Roadmap

- [ ] Add direct write-back to the ticketing system for analyst-approved recommendations
- [ ] Log analyst overrides as feedback signal to refine prompt templates
- [ ] Expand evaluation from historical-consistency testing to live analyst-agreement tracking
