<div align="center">
  <img src="assets/logo.svg" width="150" alt="Project logo" />

  <h1>Autonomous Cognitive Engine for Deep Research</h1>

  <p>
    <b>A graph-based multi-agent AI system that decomposes research goals, delegates work to specialist agents,
    synthesizes structured industry reports, and evaluates output quality with an LLM rubric.</b>
  </p>

  <p>
    Built with <b>LangGraph</b>, <b>LangSmith</b>, <b>Groq LLMs</b>, typed state management, in-memory artifact storage,
    and an extensible sub-agent registry.
  </p>

  <p>
    <a href="#why-recruiters-should-care">Why It Stands Out</a> |
    <a href="#ai-engineering-highlights">AI Engineering</a> |
    <a href="#architecture">Architecture</a> |
    <a href="#quick-start">Quick Start</a> |
    <a href="#roadmap">Roadmap</a>
  </p>
</div>

---

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent%20Workflow-111111?style=for-the-badge)
![LangSmith](https://img.shields.io/badge/LangSmith-Observability-1C1C1C?style=for-the-badge)
![Groq](https://img.shields.io/badge/Groq-LLM%20Inference-F55036?style=for-the-badge)
![Markdown](https://img.shields.io/badge/Output-Markdown%20Reports-2E7D32?style=for-the-badge)

</div>

---

## Project Snapshot

This project is a portfolio-grade prototype of an **autonomous AI research engine**. It accepts a high-level research brief, converts it into actionable tasks, routes those tasks through a graph workflow, stores intermediate artifacts, and generates a polished final Markdown industry report.

The system demonstrates the core engineering patterns used in modern AI applications:

- graph-based agent orchestration
- planner, delegator, synthesizer workflow design
- typed shared state across agent nodes
- sub-agent registration and task delegation
- LLM-based report generation
- LLM-as-judge evaluation
- observability hooks through LangSmith tracing
- artifact passing through a virtual file system

## Why Recruiters Should Care

This repository is not just a prompt wrapped in a script. It shows the ability to design an AI system with clear boundaries, traceable execution, and extensible architecture.

**What this demonstrates:**

- **Agentic system design:** breaks a complex objective into smaller executable tasks.
- **LangGraph workflow engineering:** uses `StateGraph` for controlled multi-step execution.
- **AI orchestration:** coordinates planning, delegation, synthesis, and review.
- **Typed state modeling:** uses `TypedDict` structures for predictable state flow.
- **LLM product thinking:** focuses on output quality, report structure, and evaluator feedback.
- **Production-minded extensibility:** includes a sub-agent registry that can grow into research, finance, citation, or web-search agents.

## AI Engineering Highlights

### 1. Planner-Driven Task Decomposition

`writetodos_tool` converts a user request into a structured task list. The planner asks the LLM to return JSON tasks with IDs, descriptions, and execution statuses.

```text
User brief
  -> LLM planner
  -> JSON todos
  -> graph state
```

This gives the workflow an explicit execution plan instead of relying on a single monolithic prompt.

### 2. Graph-Based Orchestration

The main workflow is implemented with LangGraph:

- `main.py` defines the orchestrator node.
- `AgentState` carries messages, todos, files, sub-agent results, and completion status.
- `should_continue` controls whether the graph loops or terminates.

The result is a controllable agent loop that can be inspected, extended, and debugged.

### 3. Specialist Sub-Agent Delegation

The project includes a `Summarization_Agent` registered through `SUBAGENT_REGISTRY`.

```python
SUBAGENT_REGISTRY = {
    "Summarization_Agent": summarization_graph,
}
```

This pattern makes it straightforward to add future agents such as:

- `Research_Agent` for web/document research
- `Financial_Agent` for investment and risk analysis
- `Citation_Agent` for source formatting
- `Critic_Agent` for factual and structural review

### 4. Artifact-Based Reasoning

Intermediate work is stored in an in-memory virtual file system through `vfs.py`. Sub-agents can write artifacts such as summaries, research notes, and final reports into shared state.

This makes the system closer to a real autonomous workspace: agents do not only chat, they produce reusable work products.

### 5. Report Synthesis

`generate_final_report` compiles the available artifacts and asks the LLM to produce a structured Markdown industry report with sections such as:

- Executive Summary
- Industry Trends
- Competitive Landscape
- Strategic Risks
- Conclusion

### 6. Evaluation Layer

`reviewer.py` implements an LLM-based rubric evaluator that scores the final report on:

- accuracy
- completeness
- structure
- overall quality

This adds a quality feedback loop and shows awareness of evaluation, one of the most important parts of applied AI engineering.

## Architecture

```text
                         +----------------------+
                         |      User Brief      |
                         +----------+-----------+
                                    |
                                    v
                         +----------------------+
                         |   Planner Tool       |
                         |   writetodos_tool    |
                         +----------+-----------+
                                    |
                                    v
                         +----------------------+
                         |   LangGraph State    |
                         |   AgentState         |
                         +----------+-----------+
                                    |
                                    v
        +---------------------------+---------------------------+
        |                           |                           |
        v                           v                           v
+---------------+          +----------------+          +----------------+
| Summarization |          | Research Notes |          | Report Writer  |
| Sub-Agent     |          | Current Stub   |          | Synthesizer    |
+-------+-------+          +-------+--------+          +-------+--------+
        |                          |                           |
        +--------------------------+---------------------------+
                                   |
                                   v
                         +----------------------+
                         |  Virtual File Store  |
                         |  state["files"]      |
                         +----------+-----------+
                                    |
                                    v
                         +----------------------+
                         |  final_report.md     |
                         +----------+-----------+
                                    |
                                    v
                         +----------------------+
                         |  Rubric Evaluator    |
                         |  reviewer.py         |
                         +----------------------+
```

## Repository Structure

```text
.
|-- main.py                    # LangGraph orchestrator and run entry point
|-- tools.py                   # Planner, delegator, report synthesis tools
|-- summarization_agent.py     # Specialist summarization sub-agent graph
|-- agent_state.py             # Typed shared state definitions
|-- vfs.py                     # In-memory virtual file artifact helpers
|-- reviewer.py                # LLM rubric evaluator for final reports
|-- run_experiments.py         # Experiment runner utilities
|-- create_dataset.py          # Dataset creation helper
|-- final_report.md            # Generated sample output
|-- docs/
|   |-- ARCHITECTURE.md        # Additional architecture notes
|   |-- USAGE.md               # Usage notes
|   |-- ROADMAP.md             # Planned improvements
|-- assets/
|   |-- logo.svg
|   |-- ARCHITECTURE_DIAGRAM.txt
```

## Quick Start

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd <your-repo-name>
```

### 2. Create a virtual environment

```bash
python -m venv .venv
.venv\Scripts\activate
```

On macOS or Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install langgraph langsmith groq python-dotenv
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```bash
GROQ_API_KEY=your_groq_api_key

# Optional, recommended for tracing
LANGSMITH_API_KEY=your_langsmith_api_key
LANGCHAIN_API_KEY=your_langsmith_api_key
LANGCHAIN_PROJECT=autonomous-research-engine
```

### 5. Run the workflow

```bash
python main.py
```

The current entry point runs a BMW electric vehicle strategy example and writes the generated output to:

```text
final_report.md
```

### 6. Evaluate the generated report

```bash
python reviewer.py
```

This evaluates `final_report.md` and prints a JSON quality score.

## Example Use Case

Input brief:

```text
Write a structured industry report on BMW's long-term electric vehicle strategy,
including sustainability goals, battery innovation, investment risks,
and global competitive positioning.
```

Expected output:

- a structured Markdown industry report
- intermediate summary artifacts stored in graph state
- optional evaluation JSON from the reviewer
- LangSmith traces when tracing keys are configured

## Core Files to Review

If you are reviewing this project as a recruiter or interviewer, start here:

- `main.py` for the LangGraph orchestration loop
- `tools.py` for LLM planning, delegation, and synthesis
- `agent_state.py` for typed state design
- `summarization_agent.py` for the sub-agent pattern
- `reviewer.py` for LLM-based evaluation
- `docs/ARCHITECTURE.md` for additional system design notes

## Current Capabilities

- Converts a research objective into structured todos
- Runs a graph-based orchestrator loop
- Delegates summarization work to a registered sub-agent
- Stores intermediate files in shared state
- Synthesizes a final Markdown report
- Evaluates output with a professional rubric
- Supports LangSmith tracing through `@traceable`

## Known Limitations

This is a strong AI engineering prototype, with several intentionally visible extension points:

- Research routing currently writes placeholder research notes.
- Routing is keyword-based and can be upgraded to schema-driven routing.
- The summarization agent currently uses a deterministic placeholder summary.
- The main script currently runs a built-in example instead of a full CLI parser.
- External citations and web/document ingestion are planned future upgrades.

## Roadmap

### Near-Term Polish

- Add command-line arguments for custom user briefs and output paths
- Add `requirements.txt` or `pyproject.toml`
- Replace keyword routing with schema-based task routing
- Add unit tests with mocked LLM calls
- Improve report template consistency

### Stronger Agent Capabilities

- Add a `Research_Agent` for background research and competitor mapping
- Add a `Financial_Agent` for market, investment, and risk analysis
- Add a `Citation_Agent` for source extraction and citation formatting
- Persist run artifacts under `runs/YYYY-MM-DD/...`

### Production-Oriented Enhancements

- Add retry and fallback policies for LLM calls
- Add structured output validation with Pydantic
- Add factual consistency checks
- Add observability dashboards through LangSmith projects
- Add dataset-driven evaluation experiments

## Interview Talking Points

This project is useful to discuss in an AI engineering interview because it shows:

- how to move from simple prompting to multi-step AI workflows
- how shared state enables agent coordination
- how graph-based orchestration improves reliability and debuggability
- how evaluation can be added around generative outputs
- how a prototype can be designed with clear paths toward production

## License

Add a license file before publishing this repository publicly.
