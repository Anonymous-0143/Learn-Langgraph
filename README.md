# Learn LangGraph 🦜🕸️

Welcome to **Learn LangGraph**, a hands-on learning repository designed to help you master building stateful, multi-actor applications with Large Language Models (LLMs) using **LangGraph**.

LangGraph is a library for building stateful, multi-actor applications with LLMs, used to create agent and multi-agent workflows. Compared to other LLM frameworks, it offers core benefits: cycle support (loops), state management, and human-in-the-loop capabilities.

---

## 📁 Repository Structure

The repository is structured sequentially to follow a step-by-step learning path:

*   **`1-BasicChatbot/`**: Fundamentals of LangGraph.
    *   `1-basicChatbot.ipynb`: Step-by-step notebook implementing:
        *   Defining a custom `State` using `TypedDict` and `Annotated` with `add_messages`.
        *   Building a simple chatbot graph with nodes and basic edges (`START` -> `llmchatbot` -> `END`).
        *   Binding tools to chat models (like Groq's Qwen-32B).
        *   Implementing conditional routing using `tools_condition` from `langgraph.prebuilt`.
        *   Managing dynamic tool execution with `ToolNode`.
        *   Streaming response states and visualizing agent graphs using Mermaid.

*   **`HumanAssistance/`**: Human-in-the-loop (HITL) workflows.
    *   `humanintheloop.ipynb`: Implementation of interactive human assistance:
        *   Using `interrupt()` to pause the graph execution and request human feedback or guidance.
        *   Persisting conversation history and graph state using checkpointers (`MemorySaver`).
        *   Resuming graph execution by sending human input via `Command(resume=...)`.
        *   Implementing custom human-in-the-loop tools alongside search tools.

---

## 🛠️ Key LangGraph Concepts Covered

1.  **State Management**: Defining the schemas of variables/data passed between nodes. How the state updates (appending vs. overwriting) using `Annotated[list, add_messages]`.
2.  **Nodes & Edges**: Nodes represent units of work (Python functions or LLM steps). Edges control the flow of execution:
    *   **Normal Edges**: Direct paths from one node to another.
    *   **Conditional Edges**: Decision points that route execution dynamically based on the current state.
3.  **Tool Integration**: Binding external search tools (`TavilySearch`) and custom python functions (e.g. `multiply`) to the LLM, enabling tool-use capabilities.
4.  **Graph Compilation & Visualization**: Compiling graphs into executables and drawing them dynamically to visualize complex workflows.
5.  **Human-in-the-Loop (HITL)**: Pausing execution using `interrupt()` and resuming with `Command(resume=...)` to incorporate human oversight, validation, or steering.
6.  **Persistence & Memory**: Implementing state checkpointing (`MemorySaver`) to enable conversational memory and session tracking across multiple turns.

---

## 🚀 Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/Anonymous-0143/Learn-Langgraph.git
cd Learn-Langgraph
```

### 2. Set Up a Virtual Environment
We recommend using `uv` or standard Python `venv`:

**Using `venv`:**
```powershell
python -m venv .venv
.venv\Scripts\activate
```

**Using `uv`:**
```bash
uv venv
uv pip install -r requirements.txt
```

### 3. Install Dependencies
If not using `uv`, install standard requirements:
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create a `.env` file in the root directory and specify your API keys:
```env
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here

# Optional: LangSmith for tracing and debugging
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=your_langchain_api_key_here
LANGCHAIN_PROJECT=learn-langgraph
```

---

## 📚 Happy Learning!
This repository serves as a personal log and learning playground for mastering agentic workflows. Feel free to explore the notebooks, run the cells, and experiment with custom agents!
