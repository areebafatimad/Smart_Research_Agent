# Study and Research Agent

This is my LangGraph assignment. I made an agent that helps me with studying: it can search for news, explain topics, do calculations, keep my notes and plan my study days.

I built it in Google Colab and used the `openai/gpt-oss-120b` model from Groq.

## What it can do

I gave it six tools:

- Tavily, for latest news with links
- Wikipedia, for explaining topics
- A calculator (only numbers and basic signs are allowed)
- Date and time for any time zone
- A notes manager, which asks me yes/no before saving or deleting
- A study planner (my own tool). I give it topics and a deadline, and it divides the days between them.

The graph is made with `StateGraph`. Memory is saved in SQLite, so it remembers the chat after a restart, and each thread ID is a separate chat. If a tool fails 3 times, it stops trying.

## How to run it

1. Open the notebook in Colab.
2. Add your own `GROQAPIKEY` and `TAVILY_API_KEY` in Secrets and allow notebook access.
3. Run the cells from top to bottom.

Then ask something like this:

```python
ask("Make a study plan for Python and SQL. Deadline 2026-12-31.", "chat1")
```

## A problem I faced

Groq's free plan has a token limit per minute, so long questions sometimes gave a rate limit error. I reduced the size of the search results. If you still get the error, wait a minute and run the cell again.
