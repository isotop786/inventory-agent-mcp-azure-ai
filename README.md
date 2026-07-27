# AI Inventory Assistant with Azure AI Agents & MCP

An AI-powered Inventory Assistant built using **Azure AI Agents**, **Azure AI Projects SDK**, and the **Model Context Protocol (MCP)**. The application demonstrates how an AI agent can invoke external tools exposed by an MCP server to retrieve live business data and make intelligent inventory recommendations.

---

## 🚀 Features

- 🤖 Azure AI Agent powered by Azure OpenAI
- 🔌 Integration with the Model Context Protocol (MCP)
- 🛠 Tool calling using Azure AI Function Tools
- 📦 Inventory analysis based on real-time tool outputs
- 📈 Sales-driven inventory recommendations
- 🐍 Built entirely with Python

---

## Demo

### Example Prompt

```
Which products should be restocked and which should be put on clearance?
```

### Example Output

```
Restock:
- Moisturizer
- Shampoo
- Skin Serum

Clearance:
- Body Spray
- Cleanser
```

---

# Architecture

```
                User
                  │
                  ▼
        Azure AI Agent
                  │
        Function Tool Calls
                  │
                  ▼
           MCP Client
                  │
          stdio Transport
                  │
                  ▼
            MCP Server
      ┌────────────────────┐
      │ Inventory Tool     │
      │ Weekly Sales Tool  │
      └────────────────────┘
                  │
                  ▼
      Inventory Recommendations
```

---

# Tech Stack

- Python 3.11+
- Azure AI Projects SDK
- Azure OpenAI
- Azure Identity
- MCP (Model Context Protocol)
- python-dotenv
- asyncio

---

# Project Structure

```
.
├── client.py          # Azure AI Agent client
├── server.py          # MCP Server exposing inventory tools
├── .env
├── requirements.txt
└── README.md
```

---

# How It Works

The application consists of two components:

## 1. MCP Server

The MCP server exposes business functions as AI tools.

Current tools:

### `get_inventory_levels()`

Returns the inventory level of each product.

Example:

```python
{
    "Moisturizer": 6,
    "Shampoo": 8,
    "Body Spray": 28,
    ...
}
```

---

### `get_weekly_sales()`

Returns last week's sales.

Example:

```python
{
    "Moisturizer": 22,
    "Shampoo": 18,
    "Body Spray": 3,
    ...
}
```

---

## 2. Azure AI Agent

The Azure AI Agent receives a user request.

When additional information is required, it automatically calls the MCP tools.

The retrieved data is then used to reason over inventory conditions and produce business recommendations.

---

# Business Rules

The AI agent follows these rules:

### Restock

```
Inventory < 10

AND

Weekly Sales > 15
```

---

### Clearance

```
Inventory > 20

AND

Weekly Sales < 5
```

These rules are supplied through the agent's system instructions while the AI performs the reasoning.

---

# Installation

Clone the repository.

```bash
git clone https://github.com/yourusername/ai-inventory-agent.git

cd ai-inventory-agent
```

Create a virtual environment.

```bash
python -m venv .venv
```

Activate it.

Windows

```bash
.venv\Scripts\activate
```

Linux / macOS

```bash
source .venv/bin/activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

---

# Environment Variables

Create a `.env` file.

```env
PROJECT_ENDPOINT=https://<your-project>.services.ai.azure.com/api/projects/<project-name>

MODEL_DEPLOYMENT_NAME=gpt-5
```

Azure authentication uses **DefaultAzureCredential**, so ensure you're authenticated using the Azure CLI:

```bash
az login
```

---

# Running the MCP Server

The client automatically launches the MCP server.

If you want to run it independently:

```bash
python server.py
```

---

# Running the Client

```bash
python client.py
```

Example session:

```
USER:
Which products should be restocked?

Agent:

Restock:
• Moisturizer
• Shampoo
• Skin Serum
```

---

# Example Workflow

```
User
   │
   ▼
Azure AI Agent
   │
   ▼
Needs Inventory Data?
   │
   ▼
Calls MCP Tool
   │
   ▼
MCP Server
   │
   ▼
Returns Inventory + Sales
   │
   ▼
Agent Reasons
   │
   ▼
Business Recommendation
```

---

# Why MCP?

The Model Context Protocol (MCP) standardizes how AI models interact with external tools and data sources.

Instead of embedding business logic inside the LLM, the agent can dynamically invoke external capabilities such as:

- Databases
- REST APIs
- ERP systems
- Inventory systems
- Internal business services

This keeps AI applications modular, scalable, and easy to maintain.

---

# Future Improvements

- SQL Database integration
- Azure AI Search integration
- Live inventory API
- Authentication & Authorization
- Product forecasting
- Automatic purchase order generation
- Power BI dashboard
- Multi-agent orchestration
- Human approval workflow

---

# Skills Demonstrated

- Agentic AI
- Azure AI Agents
- Azure OpenAI
- Model Context Protocol (MCP)
- Function Calling
- Tool Orchestration
- Async Python
- AI Workflow Design
- Business Rule Automation

---

# License

This project is licensed under the MIT License.

---

## Author

**Maruful Islam**

Software Engineer | AI Engineer

If you found this project helpful, consider giving it a ⭐ on GitHub.
