# n8n Workflows Archive

Archived [n8n](https://n8n.io/) automation workflows built during Fall 2026, covering RAG ingestion and retrieval, email drafting and classification, guardrails, HITL routing, red-teaming, and automated evaluations.

## Repository Contents (14 Files)

| # | File | Category | Summary |
| --- | --- | --- | --- |
| 1 | `1 Chatbot RAG Ingestion Pipeline (Off...` | RAG Ingestion | Offline ingestion pipeline for chatbot knowledge bases. |
| 2 | `1 RAG Ingestion Pipeline (Offline).json` | RAG Ingestion | Offline document/chunk ingestion workflow into vector storage. |
| 3 | `2 Chatbot RAG Retrieval Pipeline (Onli...` | RAG Retrieval | Online retrieval pipeline for chatbot responses. |
| 4 | `2 RAG Retrieval Pipeline.json` | RAG Retrieval | Vector search and context-assembly workflow. |
| 5 | `3 Email Advanced RAG retrieval + AI ...` | Email & RAG | Email-triggered advanced RAG retrieval and AI processing workflow. |
| 6 | `3A Input Guardrails with HITL - Decisi...` | Guardrails & HITL | Input validation with human-in-the-loop decision routing. |
| 7 | `3A Production_Ready AI Automation ...` | Production AI | Production-ready automation variant (Series 3A). |
| 8 | `3B Multi Guardrails - Student Ready.js...` | Guardrails | Multi-layer guardrail workflow tailored for student use. |
| 9 | `3B Production_Ready AI Automation ...` | Production AI | Production-ready automation variant (Series 3B). |
| 10 | `3C Component-level Red Teaming - O...` | Security & Red Teaming | Component-level adversarial testing workflow. |
| 11 | `3D Automated Rule-Based AI Evals (A...` | Evaluations | Automated rule-based evaluation pipeline. |
| 12 | `4 University Rules - AI Chatbot.json` | RAG / Chatbot | University policy and rules assistant. |
| 13 | `AI Draft Email Workflow.json` | Email Automation | Automated email drafting pipeline. |
| 14 | `AI Research and Study Assistant.json` | Research & Study | AI-assisted research and study workflow. |

> **Note:** `README.md` is also in the repository root as the documentation file alongside these 14 workflow entries.

## Prerequisites & Stack

* **[n8n](https://n8n.io/)** (self-hosted or cloud instance capable of importing workflow JSON exports).
* **LLM & Embeddings runtime:** Local [Ollama](https://ollama.com/) models and/or external API credentials depending on the workflow.
* **Vector store & integrations (where applicable):** [Qdrant](https://qdrant.tech/) (for RAG workflows), Google Workspace / email connectors, and sheets/logging nodes.

## Importing Workflows

1. Open n8n and go to **Workflows** → **Import from File**.
2. Select the target `.json` export from this repository.
3. Rebind credentials (LLM/Ollama endpoints, vector DB, email/OAuth accounts) and verify webhook/trigger URLs before activating.
4. Test with sample payloads first—especially on email-sending, HITL, or database-touching pipelines.

## Safety & Sanitization Checklist

* Confirm no API keys, tokens, cookies, internal URLs, or personal/student emails are hardcoded inside any exported JSON.
* Keep red-teaming (`3C`) and guardrail (`3A`/`3B`) workflows isolated in staging before connecting live mailboxes.
