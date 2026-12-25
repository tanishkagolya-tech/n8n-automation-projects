# AI Daily News Automation

A simple n8n workflow I built to automate my daily AI news updates. Instead of visiting multiple websites every morning, I wanted to receive the top 10 AI news updates directly in my inbox at 8 AM.

The workflow collects news from Google News RSS, processes the articles, uses an LLM to prepare a readable summary, and sends the final update through Gmail.

## Why I built this

AI is evolving quickly, and keeping up with new models, tools, research, and industry developments can be time-consuming. I built this project to make daily news tracking easier while learning how to connect AI models with real-world automation workflows.

## How it works

1. **Schedule Trigger:** Starts the workflow every day at 8 AM (IST).
2. **HTTP Request:** Fetches AI news from Google News RSS.
3. **XML:** Converts the RSS feed into structured data.
4. **Code Node:** Processes the articles for the next step.
5. **Basic LLM Chain:** Uses an OpenAI chat model to prepare the daily news summary.
6. **Gmail:** Sends the top 10 news updates to the configured email address.

## Tech stack

- n8n
- OpenAI API
- Google News RSS
- JavaScript
- Gmail

## Project structure

```text
01-AI-Daily-News-Automation/
├── workflow.json
└── README.md
```

## How to use

1. Import `workflow.json` into your n8n instance.
2. Connect your OpenAI and Gmail credentials.
3. Replace `your-email@example.com` with your email address.
4. Check the schedule and timezone.
5. Test the workflow and activate it for daily automation.

## What I learned

- Building scheduled automation workflows in n8n.
- Fetching and processing RSS feeds.
- Integrating LLMs into automated pipelines.
- Connecting AI-generated content with email delivery.
- Keeping credentials separate from exported workflow files.

## Future improvements

- Add more news categories such as data science and machine learning.
- Improve duplicate article filtering.
- Add a weekly news digest.
- Include error notifications for failed executions.

---

This is one of my hands-on projects to explore AI automation and build practical workflows using n8n.
