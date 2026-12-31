# Agent-LangSmith-LangGraph

A parallel essay evaluation workflow built with **LangGraph**, **Google Gemini** (`langchain-google-genai`), **Pydantic** structured outputs, and **LangSmith** tracing.

## How It Works

The graph uses a fan-out / join pattern to evaluate an essay across three dimensions in parallel before aggregating the results:

```
START
 ├──► evaluate_language  (score 0–10 + feedback) ─┐
 ├──► evaluate_analysis  (score 0–10 + feedback) ─┼──► final_evaluation (summary + avg_score) ─► END
 └──► evaluate_thought   (score 0–10 + feedback) ─┘
```

Each node is decorated with `@traceable` so every dimension's run, tags, and metadata are captured in **LangSmith**.

## Setup

1. Install dependencies:
   ```bash
   pip install -U langgraph langchain-google-genai pydantic python-dotenv langsmith
   ```
2. Copy `.env.example` to `.env` and add your keys:
   ```bash
   cp .env.example .env
   ```
   Required variable:
   - `GOOGLE_API_KEY` — Google Gemini API key

   Optional (for LangSmith tracing):
   - `LANGCHAIN_TRACING_V2=true`
   - `LANGCHAIN_API_KEY`
   - `LANGCHAIN_PROJECT`
3. Run the evaluator:
   ```bash
   python Main.py
   ```

> **Security Note**: Never commit your real `.env` file. If a `.env` file with live credentials was previously pushed, rotate those API keys and remove `.env` from git history.

## Files

- `Main.py` — LangGraph state definition, Pydantic evaluation schema, traced nodes, and execution entry point
- `.env.example` — Environment variable template

## License

MIT License — see [LICENSE](LICENSE).
