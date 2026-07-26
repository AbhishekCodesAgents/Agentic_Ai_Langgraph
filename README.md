# Agentic_Ai_Langgraph

# 1. Move into your project directory
cd Agentic_Ai_Langgraph

# 2. Now add your LangGraph dependencies
uv venv

.venv\Scripts\activate

uv self update

uv init

uv add langgraph langchain langchain-openai python-dotenv

Test-Path pyproject.toml

uv add langchain-anthropic

# 3. Run the python file
uv run main.py
