# Viva Coach
An AI agent that reads a public GitHub project, asks viva questions about it,
scores each answer and suggests what to revise.

## How the agent works
Gemini decides which tool to call (`list_files`, `read_file`), then asks
follow-up questions based on your answers.

## Run
1. Add `GEMINI_API_KEY = "your-key"` to `.streamlit/secrets.toml`
2. `pip install -r requirements.txt`
3. `streamlit run app.py`
