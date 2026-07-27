# ?? AI Research Agent

A **multi-source research agent** built with [LangGraph](https://github.com/langchain-ai/langgraph) and [LangChain](https://github.com/langchain-ai/langchain) that performs parallel web searches across **Google**, **Bing**, and **Reddit**, analyzes the results, and synthesizes a final comprehensive answer using GPT-4o.

---

## ??? Architecture

The agent uses a **LangGraph state machine** to orchestrate a multi-step, parallel research pipeline:

```
                   +------------------+
                   �      START       �
                   +------------------+
          +-----------------+-----------------+
          ?                 ?                 ?
   [google_search]   [bing_search]    [reddit_search]
          +-----------------+-----------------+
                            ?
                  [analyze_reddit_posts]
                            ?
                  [retrieve_reddit_posts]
          +-----------------+-----------------+
          ?                 ?                 ?
[analyze_google]  [analyze_bing]   [analyze_reddit]
          +-----------------+-----------------+
                            ?
                  [synthesize_analysis]
                            ?
                          [END]
```

### Pipeline Steps

| Step | Description |
|------|-------------|
| `google_search` | Searches Google for the user's query |
| `bing_search` | Searches Bing for the user's query |
| `reddit_search` | Searches Reddit for relevant posts |
| `analyze_reddit_posts` | Selects the most relevant Reddit URLs from search results |
| `retrieve_reddit_posts` | Fetches full content from selected Reddit posts |
| `analyze_google_results` | Analyzes and summarizes Google search results |
| `analyze_bing_results` | Analyzes and summarizes Bing search results |
| `analyze_reddit_results` | Analyzes Reddit discussion data |
| `synthesize_analysis` | Combines all analyses into a final comprehensive answer |

---

## ?? Getting Started

### Prerequisites

- Python **3.9+**
- An **OpenAI API key** (for GPT-4o)

### Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd AI_Research_Agent
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables:**

   Create a `.env` file in the project root:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

### Running the Agent

```bash
python main.py
```

You will be greeted with an interactive prompt:
```
Multi-Source Research Agent
Type 'exit' to quit

Ask me anything: What are the latest trends in AI?
```

Type `exit` to quit the agent.

---

## ?? Dependencies

| Package | Purpose |
|---------|---------|
| `langchain` | Core LLM orchestration framework |
| `langchain-openai` | OpenAI model integration (GPT-4o) |
| `langgraph` | Stateful, graph-based agent workflow |
| `python-dotenv` | Loads environment variables from `.env` |
| `pydantic` | Data validation and schema modeling |
| `typing_extensions` | Extended type hint support |

---

## ?? Project Structure

```
AI_Research_Agent/
+-- main.py              # Core agent logic and LangGraph pipeline
+-- requirements.txt     # Python dependencies
+-- pyproject.toml       # Project metadata
+-- .env                 # API keys (not committed to git)
+-- .gitignore           # Git ignore rules
+-- README.md            # This file
```

---

## ?? Security

- The `.env` file containing your API keys is excluded from version control via `.gitignore`.
- **Never commit your `.env` file or API keys to a public repository.**

---

## ??? Development Status

> **Work in Progress:** The search and analysis node implementations are currently stubbed out (returning empty results). The graph architecture and state management are fully defined and ready for the search API integrations to be plugged in.

**Planned integrations:**
- [ ] Google Custom Search API / SerpAPI
- [ ] Bing Search API
- [ ] Reddit API (PRAW)
- [ ] Full LLM-powered analysis at each node

---

## ?? License

This project is for personal/educational use. Add a license of your choice before sharing publicly.
