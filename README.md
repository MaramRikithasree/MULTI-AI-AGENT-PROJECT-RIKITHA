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


## Local Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/MaramRikithasree/MULTI-AI-AGENT-PROJECT-RIKITHA.git](https://github.com/MaramRikithasree/MULTI-AI-AGENT-PROJECT-RIKITHA.git)
   cd MULTI-AI-AGENT-PROJECT-RIKITHA
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables:**
   Create a `.env` file in the root directory and add your API keys:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   TAVILY_API_KEY=your_tavily_api_key_here
   ```

4. **Run the application:**
   ```bash
   python -m app.main
   ```
   - **Streamlit UI:** `http://localhost:8501`
   - **FastAPI Swagger Docs:** `http://127.0.0.1:9999/docs`

## API Usage

You can test the backend `/chat` endpoint directly via Swagger UI (`http://127.0.0.1:9999/docs`) or `curl`:

```bash
curl -X POST "[http://127.0.0.1:9999/chat](http://127.0.0.1:9999/chat)" \
  -H "Content-Type: application/json" \
  -d '{
    "model_name": "openai/gpt-oss-120b",
    "system_prompt": "You are a helpful AI research assistant",
    "messages": ["Explain multi-agent AI systems in 3 bullet points"],
    "allow_search": true
  }'
```
