# CRM-Agent

CRM-Agent is a Python 3.13 project scaffold for building a CRM-focused AI agent with FastAPI, LangChain, LangGraph, and GenAI integrations.

## Current stack

- **FastAPI** for the API layer
- **LangChain** and **LangGraph** for agent orchestration
- **Google GenAI** and **Groq** integrations
- **HTTPX** for HTTP requests
- **Pydantic** for data validation
- **Uvicorn** as the ASGI server

## Project status

This repository currently contains the base project setup and an empty `main.py` entry point. The app logic has not been implemented yet.

## Requirements

- Python 3.13+
- `uv`

## Setup

```bash
uv sync
```

## Run

Once the application entry point is implemented, start the API with:

```bash
uv run uvicorn main:app --reload
```

## Repository layout

```text
CRM-Agent/
├── main.py
├── pyproject.toml
├── uv.lock
└── README.md
```