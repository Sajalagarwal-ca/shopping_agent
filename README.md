# AI Shopping Agent

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![LangChain](https://img.shields.io/badge/Agent-LangChain-1C3C3C)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-Groq-F55036)

A multimodal shopping assistant that helps users discover products, compare ratings, and place orders with explicit confirmation.

This project combines a conversational agent, tool calling, image understanding, and a lightweight relational data layer to simulate an end-to-end e-commerce assistant experience.

## Why This Project Stands Out

- Multimodal experience: users can search via text or product image.
- Agentic architecture: explicit tools for search, ratings, checkout, and vision parsing.
- Transaction safety: hard guardrails enforce explicit confirmation before checkout.
- Interview-friendly design: simple local setup with deterministic data and reproducible flows.

## At a Glance

- Input modes: natural-language shopping intent + image upload.
- Decision signal: review aggregates merged into recommendation flow.
- Output: ranked product suggestions with IDs and confirmation-gated ordering.
- Storage: local SQLite for products, reviews, and order records.

## Portfolio Summary

### Problem
Online shopping decisions are often fragmented:
- Search is keyword-only and misses intent.
- Product quality signals (ratings/reviews) are disconnected from search.
- Recommendation-to-purchase flow is not conversational.
- Image-based discovery is rarely integrated into a single assistant.

### Solution
This project implements a shopping agent that:
- Understands user buying intent in natural language.
- Calls backend tools to search products and fetch live rating aggregates.
- Supports image-to-search by extracting attributes from uploaded product photos.
- Enforces an explicit confirmation gate before order placement.

## Core Features

- Conversational product discovery with optional filters for maximum price and organic preference.
- Rating-aware ranking flow using aggregated review metrics.
- Safe ordering flow that only places orders after explicit user confirmation.
- Multimodal image shopping via upload and model-based product attribute extraction.
- Streamlit chat UI with sidebar image upload flow.
- SQLite-backed persistence for products, reviews, and orders.

## Visual Walkthrough

Sample image inputs available in the repository:

| Honey | Oats | Elephant (negative/control sample) |
|---|---|---|
| ![Honey Sample](resources/honey.png) | ![Oats Sample](resources/oats.png) | ![Elephant Sample](resources/elephant.png) |

Use these files to demonstrate image-to-search behavior in the Streamlit sidebar.

## Architecture

### High-Level Components
- Frontend UI: Streamlit chat interface and image uploader.
- Orchestration Layer: LangChain agent with strict system rules.
- Tool Layer: Product search, ratings lookup, checkout, and image description tools.
- Model Layer:
  - Text/reasoning model for shopping conversation and tool orchestration.
  - Vision-capable model for image attribute extraction.
- Data Layer: SQLite database with products, reviews, and orders.

### System Diagram

```mermaid
flowchart LR
    U[User] --> UI[Streamlit App\napp.py]
    UI --> AG[LangChain Agent\nshopping_agent.py]

    AG --> T1[search_products]
    AG --> T2[get_rating]
    AG --> T3[checkout]
    AG --> T4[describe_product_image]

    T1 --> DB[(SQLite\nstore.db)]
    T2 --> API[reviews_api.py]
    API --> DB
    T3 --> DB

    T4 --> VLLM[Vision Model\nGroq: qwen3.6-27b]
    AG --> LLM[Reasoning Model\nGroq: gpt-oss-120b]
```

### Interaction Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as Streamlit UI
    participant Agent as LangChain Agent
    participant DB as SQLite
    participant Vision as Vision LLM

    alt Text shopping request
        User->>UI: "I want organic honey under $20 with rating >= 4.5"
        UI->>Agent: user message history
        Agent->>DB: search_products(query, max_price, is_organic)
        DB-->>Agent: matching products
        loop per candidate
            Agent->>DB: get_rating(product_id) via reviews API
            DB-->>Agent: avg rating + review count
        end
        Agent-->>UI: numbered recommendations with IDs
        User->>UI: explicit confirmation
        UI->>Agent: confirmation message
        Agent->>DB: checkout(product_id)
        DB-->>Agent: order created
        Agent-->>UI: order confirmation
    else Image shopping request
        User->>UI: upload product image
        UI->>Agent: image path prompt
        Agent->>Vision: describe_product_image(image_path)
        Vision-->>Agent: JSON attributes
        Agent->>DB: search_products(search_query, is_organic)
        DB-->>Agent: matching products
        Agent-->>UI: recommendations and next step
    end
```

## Tech Stack

- Language: Python 3.11+
- UI: Streamlit
- Agent Framework: LangChain
- LLM Provider: Groq
- Models:
  - openai/gpt-oss-120b (shopping assistant reasoning/tool use)
  - qwen/qwen3.6-27b (image understanding)
- Data Store: SQLite
- Environment Management: python-dotenv

## Data Model

Tables initialized in setup_db.py:
- products: catalog records with category, description, price, and organic flag.
- reviews: product-level review rows used for aggregate rating calculations.
- orders: created when checkout is explicitly confirmed.

## Repository Structure

- app.py: Streamlit web app and chat orchestration.
- shopping_agent.py: Agent setup, tool definitions, and system behavior rules.
- reviews_api.py: Rating aggregation functions against reviews table.
- setup_db.py: Database schema creation and seed data.
- resources/: Sample images for image-search testing.
- requirements.txt: Runtime dependency list.

## Safety and Behavior Guardrails

The agent prompt enforces important behavior constraints:
- Never place an order unless the user explicitly confirms.
- Never guess product IDs.
- Always reference product IDs shown in prior recommendation output.
- Use image analysis only as a query helper before normal browsing flow.

These guardrails reduce accidental transactions and make actions auditable.

## Local Setup

### 1. Clone and create environment

```bash
git clone <your-repo-url>
cd shopping_agent
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a .env file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

### 4. Initialize database

```bash
python setup_db.py
```

### 5. Run the app

Streamlit UI:

```bash
streamlit run app.py
```

Optional CLI-style agent run:

```bash
python shopping_agent.py
```

## Example Prompts

- I want to buy organic honey with 4.5+ rating and less than $20.
- Show me non-organic oils below $15.
- I want the first one, place the order.
- Analyze this image and find similar products.

## Interview Demo Script (5-7 Minutes)

1. Start with a text query:
    - "I want organic honey with 4.5+ rating under $20."
2. Explain the flow live:
    - Agent calls product search tool.
    - Agent enriches candidates with ratings.
    - Agent returns numbered options with product IDs.
3. Show safety behavior:
    - Ask the model to buy, then confirm that checkout happens only after explicit user confirmation.
4. Switch to image mode:
    - Upload resources/honey.png in the sidebar.
    - Show vision extraction -> query generation -> catalog matching.
5. Close with architecture:
    - Point to tool boundaries and why this is production-relevant for controllable AI actions.

## Engineering Decisions

- Tool-first architecture: Business operations are explicit tools instead of hidden model logic.
- Structured retrieval path: Product discovery and rating checks are separate, composable steps.
- Confirmation-gated checkout: Protects against unintended purchases.
- Lightweight persistence: SQLite simplifies local demos and interviews.
- Multimodal extension: Image extraction feeds directly into structured search.

## Known Notes

- pyproject.toml metadata currently appears inherited from another project template name/description.
- For practical local execution, use requirements.txt and the commands above.

## Portfolio Talking Points

- Demonstrates applied agent design with deterministic tool boundaries.
- Shows multimodal capability beyond text-only assistants.
- Includes transactional safety controls in system prompt design.
- Uses clean separation of concerns between UI, orchestration, and data services.

## Roadmap

- Add automated tests for tool contracts and ordering guardrails.
- Add observability traces for each tool call.
- Add authentication and user-specific order history.
- Expose a REST API layer for production-style integration.
- Replace local SQLite with managed cloud database for scale.
