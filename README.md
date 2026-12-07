<div align="center">

# 🤝 Collaborative Agents Workflows

### Multi-agent workflows that think, divide, and deliver together — built with **Google Agent Development Kit (ADK)**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Google ADK](https://img.shields.io/badge/Google-ADK-4285F4?logo=google&logoColor=white)
![Gemini](https://img.shields.io/badge/Powered%20by-Gemini-8E75B2?logo=googlegemini&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

[Features](#-features) • [Architecture](#-architecture) • [Quick Start](#-quick-start) • [Workflows](#-workflows) • [Project Structure](#-project-structure) • [Contributing](#-contributing)

</div>

---

## 📖 Overview

**Collaborative Agents Workflows** is a collection of multi-agent systems where specialized AI agents work together to solve complex tasks. Instead of one giant prompt doing everything, each agent has a focused role (researcher, writer, reviewer, and so on), and **Google ADK** orchestrates how they hand off work, share state, and loop until the result is good.

> 💡 **Why multi-agent?** Smaller, specialized agents are easier to test, debug, and improve than a single monolithic agent, and they can run in parallel for speed.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🧠 **Specialized Agents** | Each `LlmAgent` has a clear role, instructions, and tools |
| 🔗 **Sequential Workflows** | Chain agents in a pipeline with `SequentialAgent` |
| ⚡ **Parallel Execution** | Run independent agents at the same time with `ParallelAgent` |
| 🔁 **Iterative Refinement** | Loop until quality criteria are met with `LoopAgent` |
| 🧭 **Agent Delegation** | A coordinator routes tasks to sub-agents via `sub_agents` |
| 🛠️ **Tools** | Built-in tools (e.g., Google Search), custom Python function tools, and agents-as-tools |
| 💾 **Shared State & Sessions** | Agents pass data through session state using `output_key` |
| 🪝 **Callbacks** | Hooks before/after agent, model, and tool calls for logging and guardrails |
| 🧪 **Evaluation** | Test agent behavior with `adk eval` |
| 🖥️ **Dev UI** | Chat with and debug your agents locally with `adk web` |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U([👤 User Request]) --> C[🧭 Coordinator Agent]
    C --> P

    subgraph P[⚡ Parallel Research]
        direction TB
        R1[🔎 Researcher A]
        R2[🔎 Researcher B]
    end

    P --> W[✍️ Writer Agent]
    W --> L

    subgraph L[🔁 Review Loop]
        direction TB
        RV[🧐 Reviewer Agent] --> RF[🛠️ Refiner Agent]
        RF --> RV
    end

    L --> O([✅ Final Output])
```

**How the pieces fit:**

1. The **Coordinator** understands the request and delegates.
2. **Researchers** gather information in parallel and save results to shared state.
3. The **Writer** drafts using the research.
4. The **Reviewer ↔ Refiner loop** improves the draft until it passes or hits a max iteration count.

---

## 🚀 Quick Start

### Prerequisites

- Python **3.10+**
- A **Gemini API key** from [Google AI Studio](https://aistudio.google.com/) (or a Google Cloud project with Vertex AI)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/collaborative-agents-workflows.git
cd collaborative-agents-workflows

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt  # includes google-adk
```

### Configuration

Create a `.env` file inside each agent folder (or copy the template):

```bash
cp .env.example .env
```

```env
GOOGLE_API_KEY=your_api_key_here
GOOGLE_GENAI_USE_VERTEXAI=FALSE
```

### Run it

```bash
# Launch the interactive Dev UI (recommended)
adk web

# Or chat in the terminal
adk run <agent_folder_name>

# Or expose a REST API
adk api_server
```

Open **http://localhost:8000**, pick an agent from the dropdown, and start chatting. 🎉

---

## 🔄 Workflows

### 1️⃣ Sequential Pipeline
Agents run one after another, each building on the previous output.

```python
from google.adk.agents import LlmAgent, SequentialAgent
from google.adk.tools import google_search

researcher = LlmAgent(
    name="Researcher",
    model="gemini-2.5-flash",
    instruction="Research the user's topic and summarize key findings.",
    tools=[google_search],
    output_key="research_notes",      # saved to shared session state
)

writer = LlmAgent(
    name="Writer",
    model="gemini-2.5-flash",
    instruction="Write a clear article using these notes: {research_notes}",
    output_key="draft",
)

root_agent = SequentialAgent(
    name="ResearchAndWrite",
    sub_agents=[researcher, writer],
)
```

### 2️⃣ Parallel Fan-Out / Fan-In
Independent tasks run at the same time, then a merger combines the results.

```python
from google.adk.agents import ParallelAgent, SequentialAgent

parallel_research = ParallelAgent(
    name="ParallelResearch",
    sub_agents=[researcher_a, researcher_b],
)

root_agent = SequentialAgent(
    name="FanOutFanIn",
    sub_agents=[parallel_research, merger_agent],
)
```

### 3️⃣ Iterative Refinement Loop
A reviewer and refiner improve the output repeatedly.

```python
from google.adk.agents import LoopAgent

root_agent = LoopAgent(
    name="RefinementLoop",
    sub_agents=[reviewer, refiner],
    max_iterations=3,
)
```

### 4️⃣ Coordinator with Delegation
An LLM-driven router decides which specialist should handle each request.

```python
coordinator = LlmAgent(
    name="Coordinator",
    model="gemini-2.5-flash",
    instruction="Route the request to the best specialist agent.",
    sub_agents=[billing_agent, support_agent, research_agent],
)
```

---

## 📂 Project Structure

```
collaborative-agents-workflows/
├── sequential_pipeline/
│   ├── __init__.py
│   ├── agent.py            # defines root_agent
│   └── .env
├── parallel_research/
│   ├── __init__.py
│   └── agent.py
├── refinement_loop/
│   ├── __init__.py
│   └── agent.py
├── coordinator_delegation/
│   ├── __init__.py
│   └── agent.py
├── shared/
│   ├── tools.py            # custom function tools
│   └── callbacks.py        # guardrails & logging hooks
├── tests/
│   └── eval_sets/          # evaluation datasets for `adk eval`
├── requirements.txt
├── .env.example
└── README.md
```

> Each agent folder exposes a `root_agent` variable, which is what ADK looks for when you run `adk web` or `adk run`.

---

## 🧰 Tech Stack

- **[Google ADK](https://google.github.io/adk-docs/)**: agent framework and orchestration
- **Gemini models**: reasoning and generation
- **Python 3.10+**
- **Mermaid**: architecture diagrams

---

## 🗺️ Roadmap

- [ ] Add persistent memory across sessions
- [ ] Integrate MCP tool servers
- [ ] Add agent-to-agent (A2A) communication example
- [ ] Deploy to Cloud Run / Vertex AI Agent Engine
- [ ] Add observability and tracing dashboards

---


## 🙏 Acknowledgements

- [Google Agent Development Kit](https://google.github.io/adk-docs/) for the framework
- The open-source community for inspiration and feedback

<div align="center">

⭐ **If you find this project useful, please give it a star!** ⭐

</div>
