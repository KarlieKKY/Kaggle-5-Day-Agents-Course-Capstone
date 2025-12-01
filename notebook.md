# Kaggle 5-Day Agents Course - Notebook Documentation

This documentation provides a quick reference for understanding the key concepts, technologies, and components used in each notebook of the Kaggle 5-Day Agents Course. Each section includes references to the actual notebook cells where concepts are demonstrated.

---

## Day 1a - From Prompt to Action

**File:** `day-1a-from-prompt-to-action.ipynb`

### Key Technologies

- **Google ADK (Agent Development Kit)** - Main framework for building agents (Cell 9)
- **Google Gemini API** - LLM backend (Gemini 2.5 Flash Lite) (Cell 16)
- `kaggle_secrets.UserSecretsClient` - API key management (Cell 7)
- `google.genai.types` - Type definitions including HttpRetryOptions (Cell 13)

### Components Used (Cell 9)

- `Agent` - Base agent class from `google.adk.agents`
- `Gemini` - LLM model wrapper from `google.adk.models.google_llm`
- `InMemoryRunner` - Agent execution runner from `google.adk.runners`
- `google_search` - Built-in search tool from `google.adk.tools`

### Core Concepts Covered

- **Agent Creation** (Cell 16) - Building first agent with name, model, instruction, and tools
- **API Authentication** (Cell 7) - Using Kaggle secrets for GOOGLE_API_KEY
- **Retry Configuration** (Cell 13) - HttpRetryOptions for handling rate limits and errors
- **Tool Integration** (Cell 16) - Adding google_search tool to agent
- **Agent Execution** (Cells 19-27) - Using InMemoryRunner to run queries
- **Basic agent workflow** - Prompt → LLM → Tool → Response pattern

---

## Day 1b - Agent Architectures

**File:** `day-1b-agent-architectures.ipynb`

### Key Technologies

- **Google ADK** - Multi-agent framework (Cell 9)
- **Google Gemini API** - LLM for agent coordination (gemini-2.5-flash-lite)
- Agent orchestration patterns (Sequential, Parallel, Loop)

### Components Used (Cell 9)

- `Agent` - Base agent class
- `SequentialAgent` - Sequential workflow coordinator
- `ParallelAgent` - Parallel workflow coordinator
- `LoopAgent` - Loop workflow coordinator
- `AgentTool` - Wrapper to use agents as tools
- `FunctionTool` - Wrapper for Python functions

### Core Concepts Covered

- **Multi-Agent System Design** (Cell 13) - Why use teams of specialized agents vs monolithic agents
- **Research & Summarization System** (Cells 16-19) - Two-agent collaboration with LLM coordinator
- **Sequential Workflow** (Cells 26-31) - Blog post creation with outline → writer → editor
- **Parallel Workflow** (Cells 34-40) - Multiple research agents running simultaneously
- **Loop Workflow** (Cells 43-57) - Iterative refinement with reflection and improvement
- **Agent as Tool Pattern** (Cells 16-19) - Using sub-agents within a root coordinator
- **Session State** - Using `output_key` to pass data between agents

---

## Day 2a - Agent Tools

**File:** `day-2a-agent-tools.ipynb`

### Key Technologies

- **Google ADK** - Tool integration framework (Cell 11)
- **Function calling** - LLM function execution with gemini-2.5-flash-lite
- **Python function decorators** - Converting functions to ADK tools

### Components Used (Cell 11)

- `LlmAgent` - Agent with LLM capabilities
- `FunctionTool` - Converts Python functions to agent tools
- `AgentTool` - Converts agents to tools
- `BuiltInCodeExecutor` - Executes Python code in sandbox

### Core Concepts Covered

- **Custom Python Function Tools** (Cells 13-20) - Creating `get_exchange_rate` and `get_fee_for_payment_method`
- **Multi-Tool Agents** (Cell 20) - Currency agent using multiple tools simultaneously
- **Agent-as-Tool** (Cells 27-32) - Using CalculationAgent within CurrencyAgent via AgentTool
- **Code Execution Tool** (Cells 24-26) - BuiltInCodeExecutor for running Python code
- **Tool Selection** - How agents decide which tools to use based on instructions
- **Error Handling** - Checking "status" field in tool responses

---

## Day 2b - Agent Tools Best Practices

**File:** `day-2b-agent-tools-best-practices.ipynb`

### Key Technologies

- **Google ADK** - Tool framework with advanced patterns (Cell 10)
- **MCP (Model Context Protocol)** - External service integration (Cell 27)
- **Pausable Tools** - Long-running operations with user confirmation (Cells 34-56)

### Components Used

- `LlmAgent` - Agent with tool capabilities
- `McpHub` - MCP server integration from `google.adk.tools.mcp_hub`
- `App` - Application container with session management
- `Runner` - Execution runtime
- Request confirmation system for pausable workflows

### Core Concepts Covered

- **MCP Server Integration** (Cells 24-29) - Connecting to external MCP servers (tinydream image generation)
- **Pausable Tools** (Cells 31-56) - Tools that request user confirmation mid-execution
- **Workflow Resumption** (Cells 48-56) - Continuing agent execution after approval/rejection
- **Tool Design Patterns** - When to use MCP vs custom functions
- **Production Considerations** - Security, validation, and error handling

---

## Day 3a - Agent Sessions

**File:** `day-3a-agent-sessions.ipynb`

### Key Technologies

- **Google ADK** - Session management framework (Cell 10)
- **InMemorySessionService** - Temporary session storage (Cell 17)
- **DatabaseSessionService** - Persistent SQLite sessions (Cell 27)
- **EventsCompactionConfig** - Memory optimization

### Components Used (Cell 10)

- `Agent`, `LlmAgent` - Agent types
- `App` - Application container
- `Runner` - Session-aware execution
- `InMemorySessionService` - RAM-based sessions
- `DatabaseSessionService` - Database-backed sessions
- `ToolContext` - Session context for tools

### Core Concepts Covered

- **Stateful Conversations** (Cells 17-21) - Multi-turn conversations with context retention
- **Session Lifecycle** (Cell 17) - Creating, retrieving, and managing sessions
- **In-Memory Sessions** (Cells 17-21) - Temporary storage for development/testing
- **Persistent Sessions** (Cells 27-33) - SQLite database for production persistence
- **Session State Tools** (Cells 40-52) - Custom tools (`save_userinfo`, `retrieve_userinfo`) for managing session state
- **App-Based Architecture** (Cells 57-64) - Using App with EventsCompactionConfig for memory efficiency

---

## Day 3b - Agent Memory

**File:** `day-3b-agent-memory.ipynb`

### Key Technologies

- **Google ADK** - Memory framework (Cell 11)
- **InMemoryMemoryService** - Demo memory storage (keyword-based, non-persistent)
- **Memory consolidation** - LLM-powered extraction (conceptual for Vertex AI)
- **Semantic search** - Meaning-based retrieval (Vertex AI feature)

### Components Used (Cell 11)

- `LlmAgent` - Agent with memory capabilities
- `InMemoryMemoryService` - Demo memory storage from `google.adk.memory`
- `App` - Application with memory service
- `load_memory` - Built-in tool for reactive memory retrieval
- `preload_memory` - Built-in tool for proactive memory loading
- `after_agent_callback` - Hook for automatic memory saving

### Core Concepts Covered

- **Session vs Memory** (Cell 3) - Short-term (session) vs long-term (memory) distinction
- **Memory Service Setup** (Cells 18-21) - Initializing InMemoryMemoryService with App
- **Manual Memory Save** (Cells 22-25) - Using `memory_service.save()` to store conversations
- **Memory Retrieval** (Cells 26-30) - Searching memories with `memory_service.search()`
- **Reactive Pattern** (Cells 40-51) - Agent uses `load_memory` tool when needed
- **Proactive Pattern** (Cells 52-67) - `preload_memory` automatically loads relevant memories
- **Automatic Saving** (Cells 52-67) - `after_agent_callback` for hands-free memory storage
- **Memory Consolidation** (Conceptual) - Vertex AI Memory Bank feature for production

---

## Day 4a - Agent Observability

**File:** `day-4a-agent-observability.ipynb`

### Key Technologies

- **Google ADK** - Observability framework (Cell 11)
- **Python logging** - Standard logging module configuration (Cell 12)
- **ADK Web UI** - Visual debugging interface (Cell 16)
- **pandas** - DataFrame display for execution history (Cell 24)

### Components Used (Cell 11)

- `LlmAgent` - Agent with observability
- `App` - Application container
- `Runner` - Execution runtime
- `logging` module - Python's standard logging
- ADK web UI - Visual trace inspection

### Core Concepts Covered

- **Logging Configuration** (Cell 12) - Setting log levels (DEBUG, INFO) for google_adk logger
- **Intentional Bugs** (Cells 15-16) - Creating broken agent to demonstrate debugging
- **Trace Analysis** (Cells 15-20) - Using logs to identify missing tools and type errors
- **ADK Web UI** (Cell 16) - Visual interface for inspecting agent execution
- **Log Components** - LLM requests, tool calls, responses, errors
- **Debugging Workflow** - Logs → identify issue → fix → verify
- **Production Logging** - When to use built-in vs custom observability (Cell 30)

---

## Day 4b - Agent Evaluation

**File:** `day-4b-agent-evaluation.ipynb`

### Key Technologies

- **Google ADK** - Evaluation framework with `adk test` CLI (Cell 12)
- **Evaluation files** - JSON test configurations (Cells 12-15)
- **ADK Web UI** - Evaluation results visualization (Cell 17)

### Components Used

- `adk create` - CLI command to scaffold agent projects (Cell 12)
- `adk test` - CLI command to run evaluations (Cell 16)
- Test configuration files: `*.test.json`, `*.evalset.json`, `test_config.json`
- Evaluation UI - Visual inspection of results

### Core Concepts Covered

- **Agent Evaluation Concept** (Cell 4) - Systematic testing across scenarios and quality dimensions
- **Test File Structure** (Cells 12-15) - Creating evaluation JSON files with inputs and expected outputs
- **Running Evaluations** (Cell 16) - Using `adk test` command
- **Results Analysis** (Cell 17) - Interpreting pass/fail in ADK Web UI
- **Regression Detection** - Comparing evaluation runs over time
- **Trajectory Evaluation** - Assessing both final output and decision-making path
- **Evaluation Sets** - Organizing test cases for different scenarios

---

## Day 5a - Agent-to-Agent Communication

**File:** `day-5a-agent2agent-communication.ipynb`

### Key Technologies

- **A2A Protocol** (Agent2Agent) - Standard for agent communication (Cell 3)
- **Google ADK** - A2A implementation with `to_a2a()` and `RemoteA2aAgent` (Cell 11)
- **FastAPI/Starlette** - HTTP server for A2A endpoints (Cell 10)

- **Network communication** - HTTP-based agent coordination

### Components Used (Cells 10-11)

- `LlmAgent` - Agent implementation with gemini-2.5-flash-lite
- `to_a2a()` - Function to expose agent via A2A protocol
- `RemoteA2aAgent` - Proxy to consume remote A2A agents
- `AgentTool` - Wrapper for using agents as tools
- Agent cards (`.well-known/agent-card.json`) - Service discovery

### Core Concepts Covered

- **A2A Protocol** (Cell 3) - Standard for cross-framework, cross-language agent communication
- **When to Use A2A** (Cell 3) - Cross-organization, external services, different frameworks vs local sub-agents
- **Exposing Agents** (Cell 10) - Using `to_a2a()` to create HTTP endpoint
- **Consuming Remote Agents** (Cell 14) - `RemoteA2aAgent` as proxy to external services
- **Product Catalog Example** (Cells 8-18) - Customer support agent calling external product catalog
- **Agent Cards** (Cell 10) - Auto-generated capability descriptions
- **Architecture Patterns** (Cell 3) - Cross-framework, cross-language, cross-organization use cases

---

## Day 5b - Agent Deployment

**File:** `day-5b-agent-deployment.ipynb`

### Key Technologies

- **Vertex AI Agent Engine** - Google Cloud deployment platform (Cell 3)
- **Google ADK** - Development framework with `adk deploy` CLI (Cell 25)
- **Docker** - Containerization (implied in deployment)
- **Google Cloud** - Cloud platform infrastructure

### Components Used

- `adk create` - Scaffold agent project with proper structure (Cell 11)
- `adk deploy` - CLI command to deploy to Vertex AI (Cell 25)
- `RemoteAgent` - SDK client to interact with deployed agents (Cell 28)
- Vertex AI Console - Web UI for monitoring deployed agents
- Environment variables - Configuration for production

### Core Concepts Covered

- **Why Deploy** (Cell 3) - Making agents publicly available beyond local development
- **Agent Structure** (Cells 11-18) - Creating production-ready agent with `agent.py`, `requirements.txt`
- **Deployment Process** (Cells 20-25) - Using `adk deploy` to Vertex AI Agent Engine
- **Remote Agent Access** (Cells 28-32) - Using RemoteAgent SDK to query deployed agents
- **Vertex AI Integration** (Cells 14-16) - Configuring environment for Vertex AI backend
- **Monitoring** (Cell 34) - Using Google Cloud Console to track deployed agents
- **Cost Management** (Cells 36-38) - Cleanup and resource deletion
- **Vertex AI Memory Bank** (Conceptual) - Production memory service for persistent storage

---

## Capstone: Data Science Agent Report Generator

**File:** `data-science-agent-report-generator.ipynb`

### Key Technologies

- **NVIDIA NIM API** - llama-3.3-nemotron-super-49b model (Cell 1)
- **OpenAI-compatible client** - Using openai SDK with NIM endpoint (Cell 5)
- **httpx** - HTTP client with proxy support (Cell 4)
- **cli-data-explorer** - CLI tool for automated data analysis (Cell 6)
- **pandas** - Data manipulation (implied)

### Components Used

- CLI workflow automation (Cells 6-7)
- Report generation system (Cell 6)
- Path resolution and environment setup (Cell 4)
- Output capture and parsing (Cell 4)
- Markdown report generation

### Core Concepts Covered

- **End-to-End Workflow** (Cell 6) - Automated data analysis pipeline from CSV to markdown report
- **CLI Integration** (Cells 6-7) - Programmatic invocation of data analysis CLI
- **NVIDIA NIM** (Cell 1) - Using llama-3.3-nemotron-super-49b for data analysis
- **Report Generation** (Cell 6) - Automatic creation of analysis reports
- **File I/O** (Cell 4) - Path management and output extraction
- **Environment Patching** (Cell 4) - httpx proxy compatibility for OpenAI client

---

## Capstone: GPU-Accelerated Data Science Agent

**File:** `gpu-accelerated-data-science-agent.ipynb`

### Key Technologies

- **RAPIDS ecosystem** - GPU acceleration framework (Cell 7)
- **cudf.pandas** - GPU-accelerated pandas drop-in replacement (Cell 7)
- **NVIDIA Nemotron-9B-v2** - Local LLM for code generation (Cell 13)
- **llama.cpp** - Local model serving (Cell 15)
- **CUDA** - NVIDIA GPU computing platform

### Components Used (Cell 21)

- `DataScienceAgent` - Custom agent for GPU-accelerated analysis
- Local LLM server (llama-server) for inference
- cudf.pandas for transparent GPU acceleration
- Function calling for Python code execution
- Persistent execution environment

### Core Concepts Covered

- **GPU Acceleration** (Cell 7) - 2-line setup with `cudf.pandas.install()` for automatic GPU speedup
- **Local LLM Serving** (Cells 14-18) - Running Nemotron-9B locally with llama.cpp
- **DataScienceAgent** (Cell 21) - Agent that generates and executes Python code from natural language
- **Natural Language Interface** (Cells 24-33) - Asking data questions in plain English
- **GPU vs CPU Performance** (Cell 7) - Transparent acceleration without code changes
- **Function Calling** (Cell 21) - LLM generates Python code for data operations
- **Persistent State** (Cell 21) - Variables persist across requests for iterative analysis
- **Error Recovery** (Cell 21) - Automatic retry on failed code execution

---

## Quick Reference

### Common Technologies Across All Notebooks

- **Google ADK (Agent Development Kit)** - Primary framework for Days 1-5
- **Google Gemini API** - LLM backend (Gemini 2.5 Flash Lite) for course notebooks
- **Python 3.x** - Programming language
- **Kaggle Notebooks** - Development environment for course
- **google.genai.types.HttpRetryOptions** - Standard retry configuration for API calls

### Key Import Patterns

```python
# Standard ADK imports
from google.adk.agents import Agent, LlmAgent
from google.adk.models.google_llm import Gemini
from google.adk.runners import InMemoryRunner, Runner
from google.adk.tools import google_search, AgentTool, FunctionTool
from google.genai import types

# Session and memory
from google.adk.sessions import DatabaseSessionService, InMemorySessionService
from google.adk.memory import InMemoryMemoryService
from google.adk.apps.app import App

# A2A communication
from google.adk.agents import RemoteA2aAgent
from google.adk.apps.a2a import to_a2a
```

### Key Learning Path

1. **Day 1**: Basics - Single agents, multi-agent systems, workflow patterns
2. **Day 2**: Tools - Custom functions, MCP servers, pausable operations
3. **Day 3**: State - Sessions (short-term), Memory (long-term), App architecture
4. **Day 4**: Production - Observability (logging, traces), Evaluation (testing, quality)
5. **Day 5**: Advanced - A2A communication, Vertex AI deployment, Memory Bank
6. **Capstone**: Real applications - NVIDIA NIM integration, GPU acceleration, local models

### Tips for Capstone Projects

- **Review Day 2** - Tool creation patterns for custom capabilities
- **Review Day 3** - Session and memory management for stateful interactions
- **Review Day 4** - Evaluation and observability for production quality
- **Combine Concepts** - Multi-agent + tools + memory + evaluation
- **Choose Your Stack**:
  - **Cloud**: ADK + Gemini API + Vertex AI (Days 1-5 pattern)
  - **Local**: llama.cpp + Nemotron + GPU acceleration (GPU capstone pattern)
  - **Hybrid**: NVIDIA NIM API for hosted models (Report generator pattern)

### Common Patterns

- **Retry Config**: Always use `types.HttpRetryOptions` for resilient API calls
- **Agent Instructions**: Be specific about tool usage and step-by-step workflows
- **Error Handling**: Check "status" fields in tool responses
- **Cell References**: Use helper functions to organize complex workflows
- **Memory Pattern**: Session for conversation, Memory for knowledge across conversations
