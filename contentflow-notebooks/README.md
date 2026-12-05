# Azure ContentFlow Notebooks (teaching notebooks)

Three explanation-first Jupyter notebooks for learning Azure ContentFlow-style
document pipelines from a laptop, built around a simple flow:
extract text → chunk → embed → store → search, with routing, parallel
processing, and a keyword tagger in the advanced material.

## Provenance — please read first

These notebooks were created with Muse as **local teaching notebooks**.
They are **not** part of the official `Azure/contentflow` GitHub repository
and were not copied from it. They reference ContentFlow concepts and Azure
service mapping (Foundry, Azure AI Search, Storage, Cosmos DB) for learning.

Live Azure provisioning from these notebooks is **untested**: the local
teaching cells run on the laptop, while the Azure service calls are
placeholders until real endpoints, roles, dimensions, and cost are confirmed.

## Notebooks

| File | What it covers |
| --- | --- |
| `azure-contentflow-basic-advanced.ipynb` | Basic and advanced ContentFlow after login + project setup: pipeline definition, RAG ingestion, conditional routing, parallel processing, custom executor, Azure service mapping, deployment modes, evaluation/observability. Pure local Python (standard library only). |
| `azure-contentflow-basic-vnet-project.ipynb` | Basic ContentFlow with a default VNet/subnet after login + project setup: VS Code login preparation, resource group / VNet / subnet creation steps, Foundry project setup, package install before `.env` loading, and the basic pipeline. |
| `azure-contentflow-advanced-vnet-project.ipynb` | Advanced ContentFlow after login + project + VNet setup: routing, parallel processing, custom executor, Azure service mapping, and private networking with VNet/subnets. |

## How the work is split

- **Provisioning** (`az` / `azd` commands) belongs in the VS Code terminal.
- **Notebooks** hold the Python cells, `.env` loading, test calls, and notes.
- Run the package-install cell before loading `.env`, so a fresh virtual
  environment does not silently skip your endpoint and key settings.

## Running on a laptop with real model/API calls

The local teaching cells run as-is. For real Azure model/API calls:

1. Copy `.env.example` to `.env` and fill in your own values (never commit `.env`).
2. Run `az login` in the VS Code terminal.
3. Install the notebook packages:
   `azure-ai-projects>=2.3.0`, `azure-identity`, `openai`,
   `azure-search-documents`, `python-dotenv`.
4. Replace the local teaching embedding / in-memory store placeholders with
   real Foundry/OpenAI/Search calls, then enable the Azure-call flags.
5. If the Azure services are private-only (public access off), the laptop
   needs VPN/Bastion or VNet-hosted execution; public endpoints work for the
   Stage 1 laptop path.

## Environment variables

See `.env.example` for the full list, including `FOUNDRY_PROJECT_ENDPOINT`,
`CHAT_DEPLOYMENT`, `EMBEDDING_DEPLOYMENT`, `AZURE_SEARCH_ENDPOINT`,
`AZURE_SEARCH_API_KEY`, and `AZURE_SEARCH_INDEX`. All values in this repo
are placeholders.
