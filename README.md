# AI Agents Portfolio

A collection of AI agent projects built while transitioning from enterprise solutions architecture to GenAI application development.

Each project builds on the previous one, progressing from basic LLM API usage to multi-agent orchestration.

## Projects

### 01 - LLM API Basics
Foundation: calling LLM APIs, tool use / function calling, streaming responses, prompt engineering patterns.

**Tech:** Python, Anthropic API, OpenAI API

### 02 - RAG Pipeline
Retrieval Augmented Generation: embedding documents, vector search, building a Q&A system over custom data.

**Tech:** Python, LangChain, ChromaDB/pgvector, Anthropic API

### 03 - LangChain Agent
A tool-using agent that can reason, select tools, and chain actions to solve multi-step problems.

**Tech:** Python, LangChain/LangGraph, custom tools, ReAct pattern

### 04 - Multi-Agent System
Multiple specialized agents collaborating on complex tasks with a supervisor coordinating the workflow.

**Tech:** Python, CrewAI or LangGraph, agent orchestration patterns

## Setup

```bash
# Clone the repo
git clone https://github.com/shankar-balachandran/ai-agents-portfolio.git
cd ai-agents-portfolio

# Create a virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies (each project has its own requirements.txt)
cd 01-llm-api-basics
pip install -r requirements.txt
```

## Background

I'm an enterprise solutions architect with 15+ years of experience building production platforms in retail, fintech, and logistics. These projects document my journey into AI agent development — applying production engineering discipline to GenAI applications.
