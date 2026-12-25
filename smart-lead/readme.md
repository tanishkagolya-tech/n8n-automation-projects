# Smart Lead Management Automation

An n8n workflow built to automate lead collection, budget-based qualification, and lead storage. Instead of manually checking every incoming lead, the workflow separates high-budget leads from the rest and sends an email notification when a lead meets the qualification criteria.

## Workflow Overview

The workflow receives lead data through a webhook, prepares the required fields, and checks the lead's budget using an IF node.

- **Budget ≥ ₹30,000:** Save the lead and send an email notification.
- **Budget below ₹30,000:** Store the lead in a separate data table for future follow-up.

## Workflow Structure

```text
Webhook
   |
Edit Fields
   |
  If
 /  \
True  False
 |       |
Save    Insert row
lead
 |
Send a message
```

## Nodes Used

| Node | Purpose |
| --- | --- |
| Webhook | Receives incoming lead data. |
| Edit Fields | Prepares the fields required for processing. |
| If | Checks whether the lead meets the budget threshold. |
| Save lead | Stores qualified leads in a data table. |
| Insert row | Stores leads that do not meet the threshold. |
| Send a message | Sends an email notification for a qualified lead. |

## Tech Stack

- n8n
- Webhooks
- IF node
- Data Tables
- Gmail integration
- JSON

## Project Files

- Workflow JSON — the exported n8n workflow.
- README.md — project documentation and setup instructions.

## How to Run Locally or in n8n

1. Open your n8n instance.
2. Create a new workflow and select **Import from File**.
3. Import the workflow JSON file.
4. Configure the Data Table nodes and select the appropriate tables.
5. Connect your Gmail credentials and set the notification recipient.
6. Review the webhook configuration and budget condition.
7. Test the workflow using sample lead data.

The exported workflow is inactive by default. Credentials and environment-specific settings must be configured before use.

## Testing

Use the webhook's test URL while listening for a test event in n8n. Send sample data matching the fields expected by the workflow.

| Sample budget | Expected result |
| --- | --- |
| ₹50,000 | Save qualified lead and send email |
| ₹30,000 | Save qualified lead and send email |
| ₹15,000 | Store lead in the other data table |

Check the execution history, data tables, and email notification to verify that each branch works as expected.


## Future Improvements

- Add duplicate lead detection.
- Introduce additional lead qualification criteria.
- Add automated follow-up reminders.
- Track lead status and conversion rates.
- Improve error handling and execution logging.

## What I Learned

This project helped me understand how webhooks, conditional logic, data storage, and email notifications can work together in an automation workflow. It also gave me practical experience with exporting and reusing n8n workflows through JSON files.
