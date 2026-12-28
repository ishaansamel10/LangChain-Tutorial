# LangChain Tutorial

Hands-on notebooks and scripts covering LangChain fundamentals, chains/runnables, and ReAct agents.

## Project Structure

```text
LangChain-Tutorial/
├── CH-1/                                     # Fundamentals
│   ├── 1_LLM_Calls.ipynb                     # Basic LLM calls
│   ├── 2_Messages.ipynb                      # Working with messages
│   └── 3_Structured_Output.ipynb             # Structured outputs (placeholder)
├── CH-2/                                     # Chains & Runnables
│   ├── 1_first_chain.ipynb                   # First chain (placeholder)
│   ├── 2_chain_with_custom_runnable copy.ipynb # Custom runnables (placeholder)
│   ├── 3_Parallel_chains.ipynb               # Parallel chains (placeholder)
│   └── 4_conditional_chains.ipynb            # Conditional chains (placeholder)
├── CH-3/                                     # ReAct Agents
│   ├── 1_ReAct_Agent_Intro.ipynb             # Intro to ReAct agents (placeholder)
│   ├── 2_ReAct_DB_Agent.ipynb                # ReAct agent with SQLite DB (placeholder)
│   ├── init_db.py                            # SQLite DB initialization script (WIP)
│   └── SalesDB/                              # Directory for local database files
├── main.py
├── pyproject.toml
├── uv.lock
└── .python-version                           # Python 3.12
```

## Prerequisites

- Python **3.12+** (see `.python-version`)
- [uv](https://docs.astral.sh/uv/) for dependency management
- An OpenAI API key (for `langchain-openai`)

## Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/ishaansamel10/LangChain-Tutorial.git
   cd LangChain-Tutorial
   ```

2. **Install dependencies**

   ```bash
   uv sync
   ```

3. **Configure environment variables**

   Create a `.env` file in the project root (already ignored by `.gitignore`):

   ```env
   OPENAI_API_KEY=your_api_key_here
   ```

## Usage

- **Notebooks:** Open any `.ipynb` file in VS Code or Jupyter and select the `.venv` Python 3.12 kernel.
- **Entry script:**

  ```bash
  uv run python main.py
  ```

## Dependencies

Key packages declared in `pyproject.toml`:

- `langchain` (`>=1.7.1`)
- `langchain-community` (`>=0.4.2`)
- `langchain-core` (`>=1.9.6`)
- `langchain-openai` (`>=1.8.11`)
