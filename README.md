# Generative AI Tools Playground

## Project Overview

This repository is a collection of small Python example scripts that demonstrate building interactive AI tools and runnable chains using LangChain-style components and a Mistral LLM integration. The code shows how to create tools, bind them to an LLM, compose runnables (sequences and parallel flows), and call external APIs (OpenWeather and Tavily) from tool wrappers.

The intent is educational and experimental: the scripts provide bite-sized examples for developers and non-technical reviewers to understand how tools, models, and external APIs can be combined into conversational agents and runnable pipelines.

## Problem It Solves

- Helps developers prototype agent-driven utilities (weather lookup, news search, text utilities).
- Demonstrates safe tool invocation patterns (human approval middleware).
- Shows how to compose sequential and parallel LLM-driven workflows for different outputs (code generation, explanations, summaries).

This is useful for teams evaluating how to integrate LLMs with external data sources and for interview/test/demo purposes.

## Key Features

- Interactive city agent (`Agents.py`) that:
  - Exposes a `get_weather` tool (OpenWeather API) and `get_news` tool (Tavily).
  - Uses a human-approval middleware to confirm tool calls before executing them.
- News summarizer (`newssummarizer.py`) that fetches search results (Tavily) and summarizes them with the Mistral model.
- Custom tool example (`owntool.py`) showing how to declare a `@tool` and invoke it locally.
- Tool-calling demo (`toolcalling.py`) showing how to bind a tool to an LLM and process tool calls returned by the model.
- Runnable examples:
  - `sequencerunnable.py` — simple prompt → model → parser sequence.
  - `parallelrunnable.py` — runs two LLM tasks in parallel (short vs detailed explanations).
  - `runnablepassthrough.py` — generates code and a human-friendly explanation, demonstrating passthrough data between runnables.

## How It Works (High-level)

1. A script defines one or more `@tool` functions or prompt templates.
2. An LLM wrapper (ChatMistralAI) is instantiated and may be bound to tools.
3. The user runs a script and enters input (interactive or programmatic).
4. The LLM produces text or a tool call. If a tool call is requested, the script either:
   - Prompts the user for approval (middleware in `Agents.py`), or
   - Executes the tool automatically (other demos).
5. Tools call external APIs (OpenWeather, Tavily) or local functions and return structured strings or values to the agent.
6. The agent prints or returns the final output to the user.

User journey examples

- Developer: edits or composes prompts and runs `sequencerunnable.py` to quickly test prompt → model outputs.
- Demo user: runs `Agents.py`, types city names and approves tool calls to see weather/news fetched live.
- Researcher: runs `parallelrunnable.py` to compare short vs detailed LLM responses for a topic.

## Architecture & Technical Design

The repository is organized as small, independent Python example scripts. There is no central server, database, or web UI included — each script runs in-process.

Components

- LLM integration: `ChatMistralAI` (from `langchain_mistralai`) — the primary model interface used across scripts.
- Tools: Python functions decorated with `@tool` (from `langchain.tools`) such as `get_weather`, `get_news`, `get_text_length`, and `get_greeting`.
- Tool binding: some scripts bind tools to the LLM (`llm.bind_tools`) and then pass messages to the LLM which may return tool call requests.
- External services:
  - OpenWeather API (accessed by `get_weather` in `Agents.py`) — requires `OPENWEATHER_API_KEY` in environment.
  - Tavily (TavilyClient / TavilySearchResults) used for news/search examples — requires `TAVILY_API_KEY` in environment.
- Middleware: `human_approval` in `Agents.py` wraps tool calls and asks the operator to approve execution.

Data flow

- Inputs: user text (interactive input prompts) or script-driven queries.
- LLM: receives prompts and may produce plain text or tool-call instructions.
- Tools: executed either after user approval or directly; they call external APIs and return results.
- Output: printed to console via `print`/`rich.print`.

Mermaid sequence diagram

```mermaid
sequenceDiagram
  participant User
  participant Script
  participant LLM
  participant Tool
  participant ExternalAPI

  User->>Script: Run & provide input
  Script->>LLM: Prompt / message
  LLM-->>Script: Text OR Tool Call
  alt Tool Call
    Script->>User: Request approval (human_approval)
    User-->>Script: Approve/deny
    Script->>Tool: execute tool
    Tool->>ExternalAPI: HTTP request
    ExternalAPI-->>Tool: Response
    Tool-->>Script: Return result
  end
  Script-->>User: Print final response
```

## Technology Stack

| Area | Technology / Library | Why it is used |
|---|---|---|
| Language | Python | Primary language used for examples.
| LLM binding | langchain-mistralai | Provides `ChatMistralAI` wrapper for the Mistral model used in examples.
| Orchestration & tools | langchain, langchain-core, langchain-community | Tools, runnables, prompt templates, and tool binding primitives.
| Env management | python-dotenv | Loads environment variables from a `.env` file for API keys.
| HTTP / external APIs | requests (via code) and TavilyClient | Requests and Tavily client usage in examples for news/search.
| CLI printing | rich | Used for nicer console output in `Agents.py`.

These libraries are used to show canonical patterns for tool creation, tool binding to LLMs, and composing runnables.

## Project Structure

Top-level files:

- Agents.py — Interactive city assistant demonstrating tools + human approval middleware.
- newssummarizer.py — Fetches news search results (Tavily) and summarizes using the LLM pipeline.
- owntool.py — Minimal example of creating and invoking a `@tool`.
- parallelrunnable.py — Example of running two LLM tasks in parallel and returning both results.
- runnablepassthrough.py — Demonstrates passthrough data between runnables: code generation and explanation.
- sequencerunnable.py — Simple prompt → model → parser pipeline example.
- toolcalling.py — Example binding a simple `get_text_length` tool to the LLM and executing tool calls returned by the model.
- requirements.txt — Python dependencies used by the examples.

Folder tree (top-level):

```
Generative-AI-video3-/
├─ Agents.py
├─ newssummarizer.py
├─ owntool.py
├─ parallelrunnable.py
├─ runnablepassthrough.py
├─ sequencerunnable.py
├─ toolcalling.py
└─ requirements.txt
```

## Database Design

This repository does not include a database. All examples operate in-memory and use external APIs for data (OpenWeather, Tavily). If you require persistence, consider adding a small SQLite or Postgres layer and a data-access module.

Data flow summary

- User input → LLM → (optional) tool call → external API → tool returns data → LLM/Script prints result.

## Setup & Installation

1. Clone or copy the repository to your machine.
2. Ensure Python is installed and available on your PATH.
3. Create and activate a virtual environment (recommended):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # PowerShell
# or for cmd.exe
.\.venv\Scripts\activate.bat
```

4. Install Python dependencies:

```bash
pip install -r requirements.txt
```

5. Create a `.env` file in the repository root containing your API keys (example):

```
OPENWEATHER_API_KEY=your_openweather_api_key
TAVILY_API_KEY=your_tavily_api_key
```

6. Run any example script with Python. For instance:

```bash
python Agents.py
python newssummarizer.py
python toolcalling.py
```

Note: the examples are interactive and will prompt for input in the console.

## Usage Guide & Example Workflows

1) Quick interactive demo — City Agent (Agents.py)

- Run `python Agents.py`.
- Type a query such as "What is the weather in Bangalore?" or "Show news for Delhi".
- When the agent requests a tool call (to fetch weather or news), the script will ask for human approval.
- Type `yes` to allow the tool to run and display results, or `no` to deny.

2) Summarize news (newssummarizer.py)

- Run `python newssummarizer.py`.
- The script queries the Tavily search tool and prints a concise summary produced by the LLM.

3) Tool-binding demo (toolcalling.py)

- Run `python toolcalling.py` and type or paste text when prompted.
- The model may request a `get_text_length` tool call; the script will execute the tool and feed the result back to the model.

4) Runnables (sequencerunnable.py, parallelrunnable.py, runnablepassthrough.py)

- Run each script to see examples of sequential and parallel composition of prompts and models. These are useful starting points for building pipelines.

## API / Tools Documentation

There are no network HTTP endpoints exposed by this repository. Instead, the examples define callable Python tools used by the LLM. Below are the tools and how they behave.

- `get_weather(city: str) -> str` (Agents.py)
  - Description: Fetches current weather for a city using the OpenWeather API.
  - Environment variable: `OPENWEATHER_API_KEY`
  - Example return: "Weather in Mumbai: clear sky, 29°C"

- `get_news(city: str) -> str` (Agents.py)
  - Description: Uses `TavilyClient` to search for recent news for the city.
  - Environment variable: `TAVILY_API_KEY`
  - Example return: a bulleted list of latest news titles, URLs, and short snippets.

- `get_greeting(name: str) -> str` (owntool.py)
  - Simple demonstration tool that returns a greeting string.

- `get_text_length(text: str) -> int` (toolcalling.py)
  - Returns the number of characters in the provided text.

How tool calls are handled

- Some scripts use middleware (`human_approval`) to prompt the operator to accept or deny tool calls. Others programmatically execute tool calls returned by the LLM.

## Screenshots & Visuals

Add screenshots to the `docs/screenshots/` folder (create it) showing:

- Interactive session of `Agents.py` where a weather tool call is approved and a result is printed.
- `newssummarizer.py` output with summarized bullet points.
- Example of `toolcalling.py` demonstrating tool binding and response round-trip.

Suggested screenshot captions:
- "Agents.py — human approval flow & weather result"
- "newssummarizer.py — summarized AI news"
- "toolcalling.py — LLM-initiated tool call and response"

## Challenges & Solutions

- Safe tool execution: The `human_approval` middleware demonstrates asking the operator to approve tool calls before they execute, reducing accidental or unwanted external requests.
- External API reliability: Tools check responses and return error text when the API response is not successful (see `get_weather`).
- Composability: The repository demonstrates how to compose prompts and parsers using sequence and parallel runnables, which helps build reproducible pipelines.

## Future Improvements

- Add a small persistent store (SQLite) for caching API results and reducing repeated external calls.
- Add unit tests for tool behavior and integration tests for runnable chains.
- Provide a simple web UI or REST API wrapper so non-developers can use the agents without running Python scripts locally.
- Add CI (GitHub Actions) to run linting and basic smoke tests.
- Improve error handling, retries, and rate-limit handling for external APIs.

## Conclusion

This repository contains practical, readable examples for integrating an LLM (Mistral via `langchain_mistralai`) with externally callable tools and composing runnables. It is intended as a learning and prototyping playground for developers and evaluators exploring agent-tool patterns, safe tool invocation, and prompt-to-output pipeline composition.

If you'd like, I can:

- Add a `docs/screenshots` folder and generate sample screenshots (if you provide sample API keys).
- Add a small wrapper script to run any example with a single CLI command.
- Add tests and CI configuration.
