# Multi-AI Agent Research Assistant

A full-stack Multi-AI Agent web application built with **LangGraph**, **LangChain**, **FastAPI**, and **Streamlit**, powered by **Groq** LLMs and **Tavily** real-time web search.

## Features
- **Dynamic Model Selection:** Switch between active Groq models (`openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `qwen/qwen3.8-27b`).
- **Custom System Prompts:** Define custom agent personas and instructions directly from the UI.
- **Live Web Search Toggle:** Enable or disable real-time web search via Tavily Search API.
- **Decoupled Architecture:** FastAPI REST backend (`/chat`) paired with an interactive Streamlit frontend.

## Tech Stack
- **Agent Orchestration:** LangGraph (`create_react_agent`), LangChain
- **LLM Provider:** Groq API
- **Web Search:** Tavily Search API
- **Backend:** FastAPI, Uvicorn, Pydantic
- **Frontend:** Streamlit
- **Deployment / CI-CD:** Docker, Jenkins

## Project Structure
```text
MULTI-AI-AGENT-PROJECT-RIKITHA/
├── app/
│   ├── backend/         # FastAPI application & /chat endpoint
│   ├── config/          # Environment & allowed model settings
│   ├── core/            # LangGraph ReAct agent & Tavily tool integration
│   ├── frontend/        # Streamlit user interface
│   └── main.py          # Combined backend + frontend launcher
├── custom_jenkins/      # Custom Jenkins Docker setup
├── Dockerfile           # Container build configuration
├── Jenkinsfile          # CI/CD pipeline definition
├── requirements.txt     # Python dependencies
└── setup.py             # Package setup
