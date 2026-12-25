# AI Code Assistant using n8n, Gmail & Gemini

This project is an automated AI code assistant that helps me understand Python code without having to manually ask an AI chatbot for explanations every time.

I simply send an email containing my Python code, and the workflow processes it using Google Gemini. It generates a simple summary of the code and adds explanatory comments to help me understand what each part does. Both results are then sent together in an automated email.

## How It Works

1. I send an email containing Python code from a configured email address.
2. The Gmail Trigger checks for incoming emails every minute.
3. Two separate Gemini AI chains process the code:
   - One adds explanatory comments without changing the original code lines.
   - The other generates a simple summary covering the important functionality.
4. The Merge and Aggregate nodes combine both outputs.
5. Gmail sends a single email containing the summary and commented code to the configured recipient.

## Workflow Architecture

```text
           Gmail Trigger
                 |
        +--------+--------+
        |                 |
   Add Comments      Summarize Code
   (Gemini AI)       (Gemini AI)
        |                 |
        +--------+--------+
                 |
               Merge
                 |
             Aggregate
                 |
          Send Gmail Email
```

## Tech Stack

- **n8n:** Workflow automation and integration
- **Gmail:** Receiving code and delivering results
- **Google Gemini:** Code summarization and comment generation
- **Python:** Language of the code being explained

## Project Structure

```text
ai-code-assistant-gmail/
├── workflow.json
└── README.md
```

## Setup Instructions

1. Import `workflow.json` into your n8n instance.
2. Connect your Gmail and Google Gemini credentials.
3. Set the sender email address in the Gmail Trigger filter.
4. Set the recipient email address in the Send a message node.
5. Select an available Gemini model.
6. Test the workflow by sending an email containing Python code.
7. Check the output email and publish the workflow when ready.

## Example Input

```python
def square(n):
    return n * n
```

## Expected Email Output

**Code Summary:**

This function takes a number as input and returns its square by multiplying the number by itself.

**Commented Code:**

```python
# Define a function that calculates the square of a number
def square(n):
    # Multiply the number by itself and return the result
    return n * n
```

Both sections are delivered in the same automated email.

## What I Learned

- How to connect Gmail with n8n.
- How to integrate LLMs into automated workflows.
- How to use separate AI chains for different tasks.
- How to merge and aggregate multiple outputs.
- How to automate email delivery using dynamic expressions.

## Privacy and Security

This repository contains placeholder email addresses and does not include API credentials. Configure your own credentials in n8n before running the workflow. Avoid sending confidential or sensitive code to external AI services.
