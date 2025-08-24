# My Research AI Agent

This repository contains a multi-agent AI research system built with the OpenAI Agents SDK.

## Overview

The Deep Research System is an autonomous multi-agent AI system that can conduct comprehensive research on any topic by orchestrating multiple specialized agents:

- **Planner Agent**: Creates strategic search plans
- **Search Agent**: Executes web searches and summarizes results
- **Writer Agent**: Synthesizes findings into comprehensive reports
- **Push Agent**: Sends notifications when research is complete

## Key Features

- **Multi-Agent Orchestration**: Coordinated AI agents working together
- **Real-time Streaming**: Live progress updates during research
- **Gradio Web Interface**: User-friendly web UI
- **Structured Outputs**: Type-safe data flow with Pydantic models
- **Cost Optimization**: Efficient model usage and context management

## Quick Start

### Prerequisites
- Python 3.10+
- OpenAI API key
- UV package manager (recommended)

### Installation
```bash
# Clone the repository
git clone https://github.com/lalitnayyar/myresearchaiagent.git
cd myresearchaiagent

# Install dependencies
uv sync

# Set up environment variables
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY
```

### Running the System

#### Method 1: Web Interface
```bash
cd 1_deep_research/deep_research
uv run python deep_research.py
```

#### Method 2: Jupyter Notebooks
```bash
cd 1_deep_research
jupyter notebook lab1.ipynb  # Basic tutorial
jupyter notebook lab2.ipynb  # Complete system demo
```

## Project Structure

```
1_deep_research/
├── deep_research/           # Core Python modules
│   ├── deep_research.py     # Gradio web interface
│   ├── planner_agent.py     # Search planning agent
│   ├── search_agent.py      # Web search agent
│   ├── writer_agent.py      # Report writing agent
│   ├── push_agent.py        # Notification agent
│   └── research_manager.py  # Main orchestration logic
├── lab1.ipynb              # Basic OpenAI Agents SDK tutorial
└── lab2.ipynb              # Complete system demonstration
```

## Key Technologies

- **OpenAI Agents SDK**: For agent creation and management
- **Gradio**: Web interface framework
- **Pydantic**: Data validation and structured outputs
- **AsyncIO**: Concurrent processing
- **Web Search Tool**: Built-in search capabilities

## Cost Considerations

- WebSearchTool: ~$0.025 per search
- Model usage: gpt-4o-mini for cost efficiency
- Estimated cost: $0.10-0.50 per research cycle

## Features

- **Agent Specialization**: Each agent has a specific role
- **Async Orchestration**: Non-blocking execution with real-time feedback
- **Structured Outputs**: Type-safe data flow
- **Tool Integration**: Custom and hosted tools
- **Error Handling**: Graceful failure management
- **Observability**: Comprehensive monitoring and tracing

## Educational Value

This system demonstrates production-ready patterns for:
- Multi-agent coordination
- Real-world tool integration
- Async programming best practices
- Cost optimization strategies
- User experience design

## License

See LICENSE file for details.

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.