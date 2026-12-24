# LLM Chain vs AI Agent — n8n

An n8n workflow that routes chat messages to either a Basic LLM Chain or an AI Agent. Both branches use Groq-hosted models, while the agent also has access to Wikipedia and conversational memory.

## Workflow overview

The Chat Trigger receives a message, and an IF node checks whether it contains the case-sensitive keyword `agent`.

- **True:** The AI Agent handles the message using GPT-OSS 20B, with Wikipedia available as a tool and Simple Memory for conversation context.
- **False:** The Basic LLM Chain handles the message using GPT-OSS 120B.

## Workflow preview

![n8n workflow](workflow.png)

## Components

| Component | Purpose |
|---|---|
| Chat Trigger | Receives the user's message |
| IF node | Routes the message based on the keyword |
| AI Agent | Handles requests with access to a tool and memory |
| Wikipedia | Provides information the agent can look up |
| Simple Memory | Keeps recent conversation context, with a window length of 10 |
| Basic LLM Chain | Handles messages through the alternate branch |
| Groq Chat Models | Provide the language models for both branches |

## Project files

- `workflow.json` — Importable n8n workflow
- `workflow.png` — Screenshot of the workflow
- `README.md` — Project documentation

## How to run

1. Import `workflow.json` into n8n.
2. Open both Groq Chat Model nodes and select your own Groq credentials.
3. Confirm that the configured models are available to your account.
4. Check that the Basic LLM Chain uses the incoming chat message as its prompt.
5. Open the chat panel and test both routes.

## Example inputs

**Agent route:**

`agent, look up the history of artificial intelligence on Wikipedia and summarize it.`

**Basic LLM Chain route:**

`Explain machine learning in simple words.`

The keyword check is case-sensitive. `Agent` with a capital A does not match `agent`.

## What I learned

- Routing messages with conditional logic in n8n
- Connecting Groq chat models to LLM workflows
- Giving an AI agent access to an external tool and conversation memory
- Comparing a basic chain with a tool-enabled agent

## Credentials

Groq credentials are not included in this repository. Configure your own credentials in n8n before running the workflow.
