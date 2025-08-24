# Deep Research System Documentation

## Overview

The **Deep Research System** is an autonomous multi-agent AI system designed to conduct comprehensive research on any topic by orchestrating multiple specialized agents. This system demonstrates advanced agentic AI patterns using the OpenAI Agents SDK, showcasing how different AI agents can collaborate to perform complex research tasks.

## Folder Structure

```
1_deep_research/
├── deep_research/           # Core Python modules
│   ├── deep_research.py     # Gradio web interface
│   ├── planner_agent.py     # Search planning agent
│   ├── push_agent.py        # Notification agent
│   ├── research_manager.py  # Main orchestration logic
│   ├── search_agent.py      # Web search agent
│   └── writer_agent.py      # Report writing agent
├── lab1.ipynb              # Basic OpenAI Agents SDK tutorial
├── lab2.ipynb              # Complete deep research system demo
└── 1_deep_research.md      # This documentation file
```

## How to Run the System

### Prerequisites
```bash
# Ensure uv environment is activated
cd c:\ed-donneraiagent\action
uv sync

# Set environment variables
# Create .env file with:
OPENAI_API_KEY=sk-your-key-here
PUSHOVER_USER=your-pushover-user  # Optional
PUSHOVER_TOKEN=your-pushover-token  # Optional
```

### Method 1: Run Gradio Web Interface
```bash
# Navigate to the deep_research directory
cd 1_deep_research/deep_research

# Run the main Gradio application
uv run python deep_research.py

# Expected output:
# * Running on local URL:  http://127.0.0.1:7860
# * To create a public link, set `share=True` in `launch()`.
```

### Method 2: Run Jupyter Notebooks
```bash
# Start Jupyter from the 1_deep_research directory
cd 1_deep_research
jupyter notebook

# Then open:
# - lab1.ipynb (Basic tutorial)
# - lab2.ipynb (Complete system)
```

### Method 3: Direct Python Execution
```bash
# From the project root
cd c:\ed-donneraiagent\action

# Run individual components
uv run python -c "
from 1_deep_research.deep_research.research_manager import ResearchManager
import asyncio

async def main():
    manager = ResearchManager()
    async for update in manager.run('AI agent frameworks 2025'):
        print(update)

asyncio.run(main())
"
```

## Core Components Analysis

### 1. `deep_research.py` - Web Interface

**Purpose**: Gradio-based web interface for the deep research system

**How to Run**:
```bash
cd 1_deep_research/deep_research
uv run python deep_research.py
```

**Expected Output**:
```
* Running on local URL:  http://127.0.0.1:7860
* Running on public URL: https://xxxxx.gradio.live
```

**Technical Implementation**:
```python
import gradio as gr
from dotenv import load_dotenv
from research_manager import ResearchManager
```

**Key Features**:
- **Gradio Web UI**: User-friendly interface with sky theme
- **Async Generator**: Streams real-time progress updates
- **Environment Management**: Loads API keys from .env file
- **Auto-browser Launch**: Opens browser automatically with `inbrowser=True`

**Usage Flow**:
```mermaid
graph TD
    A[Start Application] --> B[Load Environment Variables]
    B --> C[Create Gradio Interface]
    C --> D[Launch Web Server]
    D --> E[User Enters Query]
    E --> F[ResearchManager.run()]
    F --> G[Stream Progress Updates]
    G --> H[Display Final Report]
    H --> I[User Can Submit New Query]
    I --> E
```

**Technical Steps**:
1. **Environment Setup**: `load_dotenv(override=True)` loads API keys
2. **Interface Creation**: Gradio blocks with sky theme
3. **Event Binding**: Button click and textbox submit trigger research
4. **Async Streaming**: `yield` statements provide real-time feedback
5. **Browser Launch**: Automatic opening with `ui.launch(inbrowser=True)`

**Cost Considerations**: Each research query costs ~$0.10-0.50 depending on search complexity

---

### 2. `planner_agent.py` - Search Planning Agent

**Purpose**: Plans and structures web searches for research queries

**How to Run Standalone**:
```bash
cd 1_deep_research/deep_research
uv run python -c "
from planner_agent import planner_agent
from agents import Runner
import asyncio

async def test():
    result = await Runner.run(planner_agent, 'AI frameworks 2025')
    print(result.final_output)
    
asyncio.run(test())
"
```

**Technical Implementation**:
```python
from pydantic import BaseModel
from agents import Agent

class WebSearchItem(BaseModel):
    reason: str      # Reasoning for search importance
    query: str       # Search term to use

class WebSearchPlan(BaseModel):
    searches: list[WebSearchItem]  # List of planned searches
```

**Key Features**:
- **Structured Output**: Uses Pydantic models for type safety
- **Search Strategy**: Generates 10 strategic search queries
- **Model**: Uses `gpt-4o-mini` for cost efficiency
- **Reasoning**: Each search includes justification

**Planning Flow**:
```mermaid
graph TD
    A[Research Query Input] --> B[Analyze Query Intent]
    B --> C[Identify Key Research Areas]
    C --> D[Generate Search Terms]
    D --> E[Add Reasoning for Each]
    E --> F[WebSearchPlan Output]
    
    subgraph "Planning Logic"
        G[Domain Analysis]
        H[Keyword Extraction]
        I[Search Diversification]
        J[Priority Ranking]
    end
    
    B --> G
    C --> H
    D --> I
    E --> J
```

**Technical Steps**:
1. **Query Analysis**: LLM analyzes research intent and scope
2. **Domain Identification**: Recognizes subject areas to explore
3. **Search Generation**: Creates diverse, targeted search terms
4. **Reasoning Assignment**: Explains why each search is important
5. **Structured Return**: Pydantic model ensures consistent format

**Expected Output Structure**:
```json
{
  "searches": [
    {
      "reason": "To identify current popular frameworks",
      "query": "most popular AI agent frameworks 2025"
    },
    {
      "reason": "To find performance comparisons", 
      "query": "AI agent framework benchmarks 2025"
    }
    // ... 8 more searches
  ]
}
```

---

### 3. `search_agent.py` - Web Search Agent

**Purpose**: Executes web searches and summarizes results

**How to Run Standalone**:
```bash
cd 1_deep_research/deep_research
uv run python -c "
from search_agent import search_agent
from agents import Runner
import asyncio

async def test():
    query = 'Search term: AI frameworks\nReason: To find popular frameworks'
    result = await Runner.run(search_agent, query)
    print(result.final_output)
    
asyncio.run(test())
"
```

**Technical Implementation**:
```python
from agents import Agent, WebSearchTool, ModelSettings

search_agent = Agent(
    name="Search agent",
    instructions=INSTRUCTIONS,
    tools=[WebSearchTool(search_context_size="low")],
    model="gpt-4o-mini",
    model_settings=ModelSettings(tool_choice="required"),
)
```

**Key Features**:
- **OpenAI WebSearchTool**: Built-in web search capability (~$0.025/search)
- **Concise Summarization**: 2-3 paragraphs, <300 words
- **Required Tool Use**: Forces agent to use search tool
- **Context Optimization**: "low" setting reduces costs

**Search Flow**:
```mermaid
graph TD
    A[Search Term + Reason] --> B[WebSearchTool Execution]
    B --> C[Web Results Retrieved]
    C --> D[Content Analysis]
    D --> E[Key Information Extraction]
    E --> F[Concise Summary Generation]
    F --> G[Quality Check]
    G --> H[Return Summary]
    
    subgraph "Search Process"
        I[Query Optimization]
        J[Result Filtering]
        K[Content Synthesis]
        L[Fact Verification]
    end
    
    B --> I
    C --> J
    D --> K
    E --> L
```

**Technical Steps**:
1. **Query Processing**: Receives search term and reasoning context
2. **Web Search**: OpenAI WebSearchTool performs internet search
3. **Result Analysis**: Processes multiple web sources
4. **Content Extraction**: Identifies key facts and insights
5. **Summary Generation**: Creates concise, factual summary
6. **Quality Control**: Ensures relevance and accuracy

**Output Format**: Plain text summary, 2-3 paragraphs, focused on facts

---

### 4. `writer_agent.py` - Report Writing Agent

**Purpose**: Synthesizes search results into comprehensive reports

**How to Run Standalone**:
```bash
cd 1_deep_research/deep_research
uv run python -c "
from writer_agent import writer_agent
from agents import Runner
import asyncio

async def test():
    input_data = '''Original query: AI frameworks
    Summarized search results: [\"LangChain is popular...\", \"AutoGen excels...\"]
    '''
    result = await Runner.run(writer_agent, input_data)
    print(result.final_output.markdown_report[:500])  # First 500 chars
    
asyncio.run(test())
"
```

**Technical Implementation**:
```python
class ReportData(BaseModel):
    short_summary: str           # 2-3 sentence summary
    markdown_report: str         # Full detailed report
    follow_up_questions: list[str]  # Additional research topics
```

**Key Features**:
- **Structured Output**: Pydantic model for consistent format
- **Comprehensive Reports**: 5-10 pages, 1000+ words
- **Markdown Format**: Professional formatting with headers, lists
- **Follow-up Suggestions**: Identifies research gaps

**Writing Flow**:
```mermaid
graph TD
    A[Query + Search Results] --> B[Content Analysis]
    B --> C[Report Outline Creation]
    C --> D[Section Development]
    D --> E[Executive Summary]
    E --> F[Follow-up Questions]
    F --> G[ReportData Assembly]
    
    subgraph "Writing Process"
        H[Theme Identification]
        I[Evidence Synthesis]
        J[Narrative Structure]
        K[Quality Assurance]
    end
    
    B --> H
    C --> I
    D --> J
    E --> K
```

**Technical Steps**:
1. **Content Analysis**: Reviews all search summaries for themes
2. **Outline Creation**: Structures logical report flow
3. **Section Writing**: Develops detailed content for each section
4. **Evidence Integration**: Weaves search results into narrative
5. **Executive Summary**: Creates concise overview
6. **Gap Identification**: Suggests areas for further research

**Output Structure**:
- **short_summary**: 2-3 sentences highlighting key findings
- **markdown_report**: Full report with headers, sections, conclusions
- **follow_up_questions**: 3-5 additional research topics

---

### 5. `push_agent.py` - Notification Agent

**Purpose**: Sends push notifications when research is complete

**How to Run Standalone**:
```bash
cd 1_deep_research/deep_research
uv run python -c "
from push_agent import push_agent
from agents import Runner
import asyncio

async def test():
    summary = 'Research complete: Found 5 popular AI frameworks'
    result = await Runner.run(push_agent, summary)
    print('Notification sent!')
    
asyncio.run(test())
"
```

**Technical Implementation**:
```python
@function_tool
def push(message: str):
    \"\"\"Send a push notification with this brief message\"\"\"
    payload = {"user": pushover_user, "token": pushover_token, "message": message}
    requests.post(pushover_url, data=payload)
    return {"status": "success"}
```

**Key Features**:
- **Custom Function Tool**: Demonstrates custom tool creation
- **Pushover Integration**: Real-world notification service
- **Required Tool Choice**: Must use push function
- **Simple API**: Just message parameter required

**Notification Flow**:
```mermaid
graph TD
    A[Report Summary] --> B[Push Agent]
    B --> C[Message Formatting]
    C --> D[push() Tool Call]
    D --> E[HTTP Request to Pushover]
    E --> F[Pushover API Processing]
    F --> G[Mobile App Notification]
    G --> H[User Alert]
    
    subgraph "Pushover Service"
        I[API Validation]
        J[Device Routing]
        K[Notification Delivery]
    end
    
    E --> I
    F --> J
    G --> K
```

**Technical Steps**:
1. **Summary Reception**: Receives report summary from writer
2. **Message Formatting**: Prepares notification text
3. **Tool Execution**: Calls push() function tool
4. **API Request**: Sends HTTP POST to Pushover
5. **Delivery Confirmation**: Returns success status

**Setup Requirements**:
- Pushover account (pushover.net)
- User key and app token in .env file
- Mobile app installed for notifications

---

### 6. `research_manager.py` - Orchestration Engine

**Purpose**: Main orchestrator that coordinates all agents in the research workflow

**How to Run Standalone**:
```bash
cd 1_deep_research/deep_research
uv run python -c "
from research_manager import ResearchManager
import asyncio

async def test():
    manager = ResearchManager()
    async for update in manager.run('Popular AI frameworks'):
        print(f'Status: {update}')
        
asyncio.run(test())
"
```

**Technical Implementation**:
```python
class ResearchManager:
    async def run(self, query: str):
        trace_id = gen_trace_id()
        with trace("Research trace", trace_id=trace_id):
            # Orchestrate all agents
```

**Key Features**:
- **Async Generator**: Streams real-time progress updates
- **Agent Orchestration**: Coordinates 4 specialized agents
- **Tracing**: OpenAI platform tracing integration
- **Error Handling**: Robust error management for failed searches
- **Parallel Processing**: Concurrent search execution with asyncio

**Orchestration Flow**:
```mermaid
graph TD
    A[User Query] --> B[Generate Trace ID]
    B --> C[Plan Searches]
    C --> D[Execute Searches in Parallel]
    D --> E[Write Report]
    E --> F[Send Notification]
    F --> G[Return Final Report]
    
    subgraph "Agent Coordination"
        H[Planner Agent]
        I[Search Agent Pool]
        J[Writer Agent]
        K[Push Agent]
    end
    
    C --> H
    D --> I
    E --> J
    F --> K
    
    subgraph "Parallel Search Execution"
        L[Search Task 1]
        M[Search Task 2]
        N[Search Task N]
        O[Result Aggregation]
    end
    
    I --> L
    I --> M
    I --> N
    L --> O
    M --> O
    N --> O
```

**Technical Steps**:
1. **Initialize Tracing**: Generate unique trace ID for monitoring
2. **Plan Searches**: Use planner_agent to create search strategy  
3. **Execute Searches**: Run search_agent calls in parallel using asyncio
4. **Handle Failures**: Skip failed searches, continue with successful ones
5. **Write Report**: Synthesize results with writer_agent
6. **Send Notification**: Alert user via push_agent
7. **Stream Updates**: Yield progress messages throughout process

**Error Handling**:
```python
try:
    result = await Runner.run(search_agent, input)
    return str(result.final_output)
except Exception:
    return None  # Skip failed searches
```

**Performance Optimization**:
- **Concurrent Searches**: Uses `asyncio.create_task()` for parallel execution
- **Progress Tracking**: Real-time status updates
- **Resource Management**: Handles API rate limits gracefully

---

## Jupyter Notebooks Analysis

### `lab1.ipynb` - OpenAI Agents SDK Basics

**Purpose**: Introduction to OpenAI Agents SDK with simple example

**How to Run**:
```bash
cd 1_deep_research
jupyter notebook lab1.ipynb
# OR
code lab1.ipynb  # If using VS Code
```

**Key Learning Objectives**:
- Basic agent creation and configuration
- Environment variable management
- Simple agent execution
- Tracing and monitoring

**Notebook Structure**:

#### Cell 1: Imports and Setup
```python
# The imports
from dotenv import load_dotenv
from agents import Agent, Runner, trace
```

#### Cell 2: Environment Variables
```python
# Environment variables are stored in the .env file
load_dotenv(override=True)
```

#### Cell 3: Agent Creation
```python
# Make an agent with name, instructions, model
agent = Agent(
    name="Jokester", 
    instructions="You are a joke teller", 
    model="gpt-4.1-mini"
)
```

#### Cell 4: Agent Execution
```python
# Run the joke with Runner.run(agent, prompt) then print final_output
with trace("Telling a joke"):
    result = await Runner.run(agent, "Tell a joke about Autonomous AI Agents")
    print(result.final_output)
```

**Technical Concepts Demonstrated**:
- **Agent Configuration**: Name, instructions, model selection
- **Async Execution**: Using `await Runner.run()`
- **Tracing**: Monitoring agent behavior with OpenAI platform
- **Result Handling**: Accessing `final_output`

**Expected Output**:
```
Why did the autonomous AI agent bring a ladder to work?

Because it wanted to reach new heights in productivity!
```

**Learning Flow**:
```mermaid
graph TD
    A[Import Dependencies] --> B[Load Environment]
    B --> C[Create Simple Agent]
    C --> D[Execute with Tracing]
    D --> E[View Results]
    E --> F[Check Trace on OpenAI Platform]
```

---

### `lab2.ipynb` - Complete Deep Research System

**Purpose**: Comprehensive demonstration of multi-agent research system

**How to Run**:
```bash
cd 1_deep_research
jupyter notebook lab2.ipynb
# Execute cells sequentially for best results
```

**Key Learning Objectives**:
- Multi-agent orchestration patterns
- Tool integration (WebSearchTool)
- Structured outputs with Pydantic
- Custom function tools
- Async programming patterns
- Cost management strategies

**Notebook Structure & Code Analysis**:

#### Section 1: Imports and Setup
```python
# Comprehensive imports including all agent components
from agents import Agent, WebSearchTool, trace, Runner, function_tool
from agents.model_settings import ModelSettings
from pydantic import BaseModel
from dotenv import load_dotenv
import asyncio, os, requests
from IPython.display import display, Markdown
```

#### Section 2: Search Agent Definition
```python
search_agent = Agent(
    name="Search agent",
    instructions=INSTRUCTIONS,
    tools=[WebSearchTool(search_context_size="low")],
    model="gpt-4o-mini",
    model_settings=ModelSettings(tool_choice="required"),
)
```

**Key Features Demonstrated**:
- **Tool Integration**: WebSearchTool with cost optimization
- **Required Tool Use**: Ensures agent uses search capability
- **Model Selection**: Cost-effective model choice

#### Section 3: Planner Agent with Structured Output
```python
class WebSearchItem(BaseModel):
    reason: str  # Reasoning for search importance
    query: str   # Search term to use

class WebSearchPlan(BaseModel):
    searches: list[WebSearchItem]

planner_agent = Agent(
    name="PlannerAgent",
    instructions=INSTRUCTIONS,
    model="gpt-4o-mini",
    output_type=WebSearchPlan,  # Structured output
)
```

**Key Features Demonstrated**:
- **Pydantic Models**: Type-safe structured outputs
- **Schema Definition**: Clear data structures
- **Validation**: Automatic input/output validation

#### Section 4: Writer Agent with Complex Output
```python
class ReportData(BaseModel):
    short_summary: str
    markdown_report: str
    follow_up_questions: list[str]

writer_agent = Agent(
    name="WriterAgent",
    instructions=INSTRUCTIONS,
    model="gpt-4o-mini",
    output_type=ReportData,
)
```

#### Section 5: Custom Function Tool
```python
@function_tool
def push(message: str):
    \"\"\"Send a push notification with this brief message\"\"\"
    payload = {"user": pushover_user, "token": pushover_token, "message": message}
    requests.post(pushover_url, data=payload)
    return {"status": "success"}

push_agent = Agent(
    name="Push agent",
    instructions=INSTRUCTIONS,
    tools=[push],
    model="gpt-4o-mini",
    model_settings=ModelSettings(tool_choice="required")
)
```

**Key Features Demonstrated**:
- **Custom Tools**: Creating domain-specific functions
- **External API Integration**: Real-world service connectivity
- **Tool Decoration**: `@function_tool` wrapper

#### Section 6: Orchestration Functions
```python
async def plan_searches(query: str):
    \"\"\"Plan search strategy\"\"\"
    result = await Runner.run(planner_agent, f"Query: {query}")
    return result.final_output

async def perform_searches(search_plan: WebSearchPlan):
    \"\"\"Execute searches in parallel\"\"\"
    tasks = [asyncio.create_task(search(item)) for item in search_plan.searches]
    results = await asyncio.gather(*tasks)
    return results

async def search(item: WebSearchItem):
    \"\"\"Individual search execution\"\"\"
    input_text = f"Search term: {item.query}\\nReason: {item.reason}"
    result = await Runner.run(search_agent, input_text)
    return result.final_output
```

**Key Features Demonstrated**:
- **Async Coordination**: Non-blocking agent execution
- **Parallel Processing**: Multiple searches simultaneously
- **Task Management**: `asyncio.create_task()` usage

#### Section 7: Main Execution Flow
```python
query = "What are the most popular and successful AI Agent frameworks in May 2025"

with trace("Research trace"):
    print("Starting research...")
    search_plan = await plan_searches(query)
    search_results = await perform_searches(search_plan)
    report = await write_report(query, search_results)
    await send_push(report)
    print("Hooray!")

display(Markdown(report.markdown_report))
```

**Technical Concepts Demonstrated**:
- **Multi-Agent Coordination**: Sequential and parallel execution
- **Tool Integration**: Multiple tool types working together
- **Structured Outputs**: Type-safe data flow
- **Async Patterns**: Modern Python concurrency
- **Error Handling**: Graceful failure management
- **Cost Optimization**: Strategic model and context choices
- **Real-time Feedback**: Progress tracking and display

**Complete Workflow**:
```mermaid
graph TD
    A[User Query Input] --> B[Plan Research Strategy]
    B --> C[Execute Parallel Searches]
    C --> D[Aggregate Results]
    D --> E[Generate Comprehensive Report]
    E --> F[Send Notification]
    F --> G[Display Final Report]
    
    subgraph "Agent Execution"
        H[Planner Agent]
        I[Search Agent Pool]
        J[Writer Agent]
        K[Push Agent]
    end
    
    B --> H
    C --> I
    E --> J
    F --> K
    
    subgraph "Data Flow"
        L[WebSearchPlan]
        M[Search Summaries]
        N[ReportData]
        O[Notification]
    end
    
    H --> L
    I --> M
    J --> N
    K --> O
```

**Cost and Performance Considerations**:
- **Search Costs**: ~$0.025 per WebSearchTool call
- **Model Costs**: gpt-4o-mini for cost optimization
- **Context Management**: "low" setting reduces token usage
- **Parallel Execution**: Faster completion times
- **Error Resilience**: Failed searches don't stop the process

**Expected Timeline**: Complete research cycle takes 2-5 minutes depending on query complexity.

## System Architecture

### Agent Communication Flow

```mermaid
graph TB
    subgraph "User Interface"
        UI[Gradio Web Interface]
        NB[Jupyter Notebooks]
    end
    
    subgraph "Orchestration Layer"
        RM[Research Manager]
        TR[Tracing System]
    end
    
    subgraph "Agent Layer"
        PA[Planner Agent]
        SA[Search Agent]
        WA[Writer Agent]
        PU[Push Agent]
    end
    
    subgraph "External Services"
        OAI[OpenAI API]
        WS[Web Search]
        PO[Pushover]
    end
    
    UI --> RM
    NB --> RM
    RM --> TR
    RM --> PA
    RM --> SA
    RM --> WA
    RM --> PU
    
    PA --> OAI
    SA --> OAI
    SA --> WS
    WA --> OAI
    PU --> OAI
    PU --> PO
```

### Data Flow Architecture

```mermaid
sequenceDiagram
    participant User
    participant ResearchManager
    participant PlannerAgent
    participant SearchAgent
    participant WriterAgent
    participant PushAgent
    
    User->>ResearchManager: Submit Query
    ResearchManager->>PlannerAgent: Plan Searches
    PlannerAgent-->>ResearchManager: WebSearchPlan
    
    loop For Each Search
        ResearchManager->>SearchAgent: Execute Search
        SearchAgent-->>ResearchManager: Search Summary
    end
    
    ResearchManager->>WriterAgent: Write Report
    WriterAgent-->>ResearchManager: ReportData
    
    ResearchManager->>PushAgent: Send Notification
    PushAgent-->>ResearchManager: Status
    
    ResearchManager-->>User: Final Report
```

## Technical Requirements

### Environment Setup
- **Python**: 3.10+ required
- **Package Manager**: uv (recommended)
- **API Keys**: OpenAI API key required
- **Optional**: Pushover account for notifications

### Dependencies
```toml
# Key dependencies from pyproject.toml
openai-agents>=0.0.6
gradio>=5.22.0
python-dotenv>=1.0.1
pydantic>=2.10
requests>=2.32.3
```

### Cost Considerations
- **WebSearchTool**: ~$0.025 per search call
- **Model Usage**: gpt-4o-mini for cost optimization
- **Context Size**: "low" setting to minimize costs
- **Estimated Cost**: $0.10-0.50 per complete research cycle

## Running the System

### Method 1: Gradio Web Interface
```bash
cd 1_deep_research/deep_research
uv run python deep_research.py
```

### Method 2: Jupyter Notebooks
```bash
# Basic tutorial
jupyter notebook lab1.ipynb

# Complete system demo
jupyter notebook lab2.ipynb
```

### Method 3: Direct Python Execution
```python
from research_manager import ResearchManager

async def main():
    manager = ResearchManager()
    async for update in manager.run("Your research query"):
        print(update)

# Run with asyncio.run(main())
```

## Key Design Patterns

### 1. **Agent Specialization**
Each agent has a specific, well-defined role:
- **Planner**: Strategic thinking and planning
- **Search**: Information gathering and summarization
- **Writer**: Synthesis and comprehensive reporting  
- **Push**: Communication and notification

### 2. **Structured Outputs**
Pydantic models ensure type safety and consistent data flow:
```python
class WebSearchPlan(BaseModel):
    searches: list[WebSearchItem]

class ReportData(BaseModel):
    short_summary: str
    markdown_report: str
    follow_up_questions: list[str]
```

### 3. **Async Orchestration**
Non-blocking execution with real-time feedback:
```python
async def run(self, query: str):
    # Yield progress updates
    yield "Planning searches..."
    # Async agent coordination
    tasks = [asyncio.create_task(search(item)) for item in plan.searches]
```

### 4. **Tool Integration**
Seamless integration of hosted and custom tools:
- **Hosted Tools**: WebSearchTool for web search
- **Custom Tools**: function_tool decorator for notifications

### 5. **Observability**
Comprehensive monitoring and debugging:
- **Tracing**: OpenAI platform integration
- **Progress Streaming**: Real-time status updates
- **Error Handling**: Graceful failure management

## Educational Value

This system demonstrates:
- **Multi-agent orchestration** patterns
- **Real-world tool integration**
- **Async programming** best practices
- **Structured output** design
- **Cost optimization** strategies
- **Production-ready** error handling
- **User experience** design with streaming updates

The Deep Research System serves as an excellent example of how to build production-ready agentic AI applications that can be deployed in real business scenarios.