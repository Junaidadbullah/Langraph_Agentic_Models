# LangGraph Agentic Models

A repository dedicated to designing, building, and deploying stateful, controllable, and multi-agent AI workflows using **LangGraph** and **LangChain**.

---

## 🚀 Overview

This project showcases graph-based Agentic AI patterns built with **LangGraph**. By representing agent workflows as cyclical graphs, it enables robust state management, conditional branching, human-in-the-loop interactions, and complex multi-agent collaboration.

---

## ✨ Key Features

* **Stateful Graph Orchestration**: Maintain and pass structured state seamlessly across nodes and edges.
* **Cyclical & Dynamic Execution**: Support for loops, dynamic branching, and adaptive reasoning paths.
* **Multi-Agent Collaboration**: Specialized worker agents coordinated via supervisor/hierarchical patterns.
* **Tool Calling & External Retrieval**: Integrated tools for web search, document parsing, and API interactions.
* **Human-in-the-Loop Ready**: Breakpoints and state persistence for human approval and review steps.

---

## 📁 Repository Structure

```text
├── agents/             # Node definitions, prompts, and agent logic
├── graphs/             # StateGraph definitions, nodes, and conditional edges
├── tools/              # Custom tools, external API wrappers, and search integrations
├── state/              # Typed state schemas (TypedDict / Pydantic models)
├── app.py              # Application entry point and runner
├── requirements.txt    # Project dependencies
└── README.md           # Documentation

```

---

## 🛠️ Tech Stack

* **Language**: Python 3.10+
* **Agent Orchestration**: LangGraph, LangChain
* **LLM Providers**: OpenAI / Groq / Anthropic / Local LLMs (Ollama)
* **Dependency & Env Management**: `uv` / `pip`

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Junaidadbullah/Langraph_Agentic_Models.git
cd Langraph_Agentic_Models

```

### 2. Set Up Virtual Environment

**Using `uv`:**

```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

```

**Using standard `venv`:**

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
# or using uv:
uv pip install -r requirements.txt

```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
OPENAI_API_KEY=your_openai_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
LANGCHAIN_API_KEY=your_langchain_api_key_here
LANGCHAIN_TRACING_V2=true

```

---

## 🚦 How to Run

Execute the main graph application:

```bash
python app.py

```

---

## 🤝 Contributing

Contributions, feature suggestions, and pull requests are always welcome! Feel free to open an issue to discuss new graph architectures or improvements.

---

## 📄 License

Distributed under the MIT License.