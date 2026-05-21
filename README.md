# Financial Performance Reporting Agent

A multi-step AI agent that analyzes company financials from a CSV, researches competitors on the web, compares performance, iterates with feedback, and produces a written report. Built with [LangGraph](https://langchain-ai.github.io/langgraph/), [Groq](https://groq.com/) (Llama 3.3 70B), [Tavily](https://tavily.com/) search, and a [Streamlit](https://streamlit.io/) UI.

## Features

- Upload company financial data as CSV
- LLM-driven analysis of revenue, costs, and net income trends
- Automated competitor research via Tavily web search
- Performance comparison with named competitors
- Revision loop: critique → additional research → refined comparison
- Final financial report in the UI

## How it works

```mermaid
flowchart TD
    A[gather_financials] --> B[analyze_data]
    B --> C[research_competitors]
    C --> D[compare_performance]
    D -->|revisions remaining| E[collect_feedback]
    E --> F[research_critique]
    F --> D
    D -->|max revisions reached| G[write_report]
    G --> H[END]
```

## Prerequisites

- Python 3.10+
- [Groq API key](https://console.groq.com/)
- [Tavily API key](https://tavily.com/)

## Setup

1. Clone the repository:

   ```bash
   git clone <your-repo-url>
   cd finance-agent-groq
   ```

2. Create a virtual environment and install dependencies:

   ```bash
   python -m venv venv
   source venv/bin/activate   # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root (see `.env.example`):

   ```env
   GROQ_API_KEY=your_groq_api_key
   TAVILY_API_KEY=your_tavily_api_key
   ```

   Never commit `.env` to version control.

## Run the app

```bash
streamlit run finance_agent.py
```

Open the URL shown in the terminal (typically http://localhost:8501).

1. Enter your analysis task (or use the default).
2. List competitor names, one per line (e.g. `Microsoft`, `Nvidia`, `Google`).
3. Upload a CSV with your company’s financials.
4. Set **Max Revisions** (how many feedback/research cycles to run).
5. Click **Start Analysis**.

Sample data is provided at `data/financials.csv`.

## CSV format

The CSV should include yearly financial columns. Example:

| Year | Revenue | Cost of Goods Sold | Operating Expenses | Net Income |
|------|---------|--------------------|--------------------|------------|
| 2023 | 7500000 | 4000000            | 2000000            | 1500000    |

Column names can vary; the agent receives the full table as text for analysis.

## Project structure

```
finance-agent-groq/
├── finance_agent.py      # LangGraph agent + Streamlit UI
├── data/
│   └── financials.csv    # Sample financial data
├── requirements.txt
├── .env.example
└── README.md
```

## Configuration

| Variable         | Description                          |
|------------------|--------------------------------------|
| `GROQ_API_KEY`   | API key for Groq LLM inference       |
| `TAVILY_API_KEY` | API key for Tavily web search        |

The default model is `llama-3.3-70b-versatile`. Change `llm_name` in `finance_agent.py` to use another [Groq model](https://console.groq.com/docs/models).