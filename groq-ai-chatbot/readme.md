# Groq AI Chatbot with Conversational Memory

An AI chatbot built using n8n, Groq, and an AI Agent. It receives chat messages, generates responses using an LLM, and uses Simple Memory to maintain conversational context.

## Workflow Architecture

```text
Chat Trigger → AI Agent → Chat Response
                    ↑
          Groq Chat Model
          Simple Memory
```

## Features

- Interactive chat interface
- AI-generated responses using Groq
- Conversational context with a memory window of 10
- Reusable and importable n8n workflow

## Tech Stack

- n8n
- Groq API
- GPT-OSS 120B
- AI Agent
- Simple Memory

## Project Structure

```text
groq-ai-chatbot/
├── workflow.json
└── README.md
```

## Setup Instructions

1. Open your n8n instance.
2. Import `workflow.json`.
3. Open the Groq Chat Model node and configure your Groq API credentials.
4. Check that the AI Agent is connected to the chat model and Simple Memory.
5. Open the chat interface and send a message to test the workflow.
6. Save and publish the workflow when ready.

## Example Use Cases

- General question answering
- Interactive AI conversations
- Learning how LLMs and memory work in n8n

## Security Note

Keep your API keys private. Credentials must be configured separately in n8n and should never be committed to GitHub.
