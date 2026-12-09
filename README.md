# AI Research Agent

An AI-powered research assistant built using **Groq LLM and Tavily API** that intelligently uses external tools to answer user queries.

The agent can search the web for current information and perform mathematical calculations by dynamically calling Python functions based on the user's question.

## Features

- **Intelligent Tool Calling:** LLM decides when and which tool to use.
- **Web Search:** Fetches current information using Tavily Search API.
- **Calculator:** Performs mathematical calculations using a custom Python function.
- **Agent Loop:** Supports multiple tool calls until the task is completed.
- **Dynamic Tool Execution:** Executes tools through a centralized tool registry.
- **Conversation History:** Maintains message history throughout agent execution.
- **Error Handling:** Handles tool execution and API-related errors.

## Tech Stack

- Python
- Groq API
- LLM (openai/gpt-oss-120b)
- Tavily Search API
- JSON
- Python-dotenv

## How It Works

The agent follows a tool-calling architecture:

1. User submits a question.
2. The question is sent to the Groq LLM.
3. The LLM analyzes the question and decides whether a tool is required.
4. If necessary, the LLM requests a tool call.
5. The Python application executes the requested function.
6. The tool result is sent back to the LLM.
7. The LLM processes the result and generates the final response.

### Architecture

```text
       User Question
             |
             v
          Groq LLM
             |
             v
       Tool Selection
             |
       +-----+-----+
       |           |
       v           v
   Web Search   Calculator
    (Tavily)     (Python)
       |           |
       +-----+-----+
             |
             v
       Tool Results
             |
             v
          Groq LLM
             |
             v
        Final Answer
```

## Project Structure

```text
AI-Research-Agent/
│
├── src/
│   └── ai_agent/
│
├── ai_agent.py
├── README.md
├── pyproject.toml
├── uv.lock
├── .gitignore
└── .python-version
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ABHISHEKJANAGAL/AI-Research-Agent.git
```

### 2. Navigate to the Project Directory

```bash
cd AI-Research-Agent
```

### 3. Install Dependencies

Install the required packages using uv:

```bash
uv sync
```

### 4. Configure API Keys

Create a `.env` file in the project root directory.

Add your API keys:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

### 5. Run the Agent

```bash
uv run python ai_agent.py
```

## Example Queries

**Web Search:**

```text
What are the latest developments in Artificial Intelligence?
```

**Mathematical Calculation:**

```text
Calculate 15% of 5000.
```

**Multiple Tool Usage:**

```text
Find the current population of India
and calculate 10% of that population.
```

## Key Concepts Implemented

- LLM Function Calling
- AI Agent Architecture
- Tool Registry
- Dynamic Function Execution
- Agent Execution Loop
- API Integration
- Context and Message Management

## Future Improvements

- Add more tools and external APIs.
- Implement conversation memory.
- Add a web-based user interface.
- Improve calculator expression validation.
- Introduce more advanced agent workflows.

## Author

**Abhishek Janagal**

Aspiring AI Developer | Python | Java | Generative AI

---

If you find this project interesting, consider giving it a star.
