# Customer Support Triage

An [n8n](https://n8n.io) workflow that automatically triages inbound customer support emails. It reads new messages from Gmail, uses an LLM to classify each one and draft a reply, and sends that reply back to the customer as a threaded response — all without human intervention.

> ⚠️ The workflow ships **inactive** and replies to customers automatically once enabled. Read the [Before you go live](#before-you-go-live) section first.

## What it does

1. **Watches your inbox.** A Gmail trigger polls for new email once an hour.
2. **Classifies the request.** An OpenAI model (`gpt-4o-mini`) reads the subject, sender, and snippet and returns a structured classification — `category`, `priority`, and a one-line `summary`.
3. **Normalizes the data.** A Set node pulls the important fields (sender, subject, snippet, thread ID, message ID, and the classifier output) into a clean shape for the next step.
4. **Drafts a reply.** A second OpenAI model writes a warm, on-brand response based on the original email and the classification. Urgent items and complaints get an escalation line.
5. **Replies in-thread.** The drafted body is sent back to the original sender as a reply on the same Gmail thread.

## Flow

```
Gmail Trigger  →  Classify (OpenAI)  →  Edit Fields  →  Draft Reply (OpenAI)  →  Reply to Customer
```

| Node | Type | Purpose |
|------|------|---------|
| Gmail Trigger | `gmailTrigger` | Polls Gmail hourly for new messages |
| Message a model1 | `openAi` (langchain) | Classifies category / priority / summary as JSON |
| Edit Fields | `set` | Extracts and renames the fields used downstream |
| Message a model | `openAi` (langchain) | Generates the customer-facing reply |
| Reply to a message | `gmail` | Sends the reply to the original sender only |

### Classification schema

The classifier is prompted to return a single JSON object:

```json
{
  "category": "refund | technical | billing | general | complaint",
  "priority": "low | medium | high | urgent",
  "summary": "one sentence describing the customer's issue"
}
```

### Reply rules

The reply-drafting prompt is constrained to:

- Keep responses under 150 words
- Acknowledge the issue in the first line
- Avoid concrete commitments (no specific refund timelines or amounts)
- Sign off as **"Best regards, The Support Team"**
- Add an escalation line when `priority` is `urgent` or `category` is `complaint`

## Prerequisites

- A running n8n instance (self-hosted or cloud)
- A **Gmail account** with OAuth2 credentials configured in n8n
- An **OpenAI API key** with access to `gpt-4o-mini`

## Setup

1. **Import the workflow.** In n8n, go to *Workflows → Import from File* and select `workflow/customer-support-triage.json`.
2. **Connect Gmail.** Open both Gmail nodes and select (or create) your **Gmail OAuth2** credential.
3. **Connect OpenAI.** Open both *Message a model* nodes and select (or create) your **OpenAI API** credential.
4. **Set your company name.** In the *Message a model* (reply) node, replace the `[Your Company]` placeholder in the system prompt with your actual company name.
5. **Test before activating.** Run the workflow manually against a test email and confirm the classification and reply look right.
6. **Activate** the workflow when you're satisfied.

## Configuration notes

- **Polling frequency** is set to hourly on the Gmail Trigger. Adjust `pollTimes` if you need faster (or slower) pickup.
- **Reply scope** uses `replyToSenderOnly`, so it will not reply-all to threads with multiple recipients.
- **Model choice** is `gpt-4o-mini` for both steps to keep cost low. Swap to a larger model for higher-quality replies.

## Before you go live

This workflow sends emails to real customers automatically. A few things worth checking before you enable it:

- **Auto-reply blast radius.** Every new email that matches the trigger gets an automated reply. Consider adding a Gmail label/filter or an `IF` node so it only responds to genuine support requests, not newsletters, receipts, or internal mail.
- **Human-in-the-loop option.** For higher-stakes categories (`complaint`, `urgent`), you may want to route to a review/approval step or an internal notification instead of replying directly.
- **Prompt/JSON hardening.** The classifier system prompt contains a small formatting quirk in the example JSON (`{ }` appears before the field list). If you see the model returning malformed output, tidy that prompt so the braces wrap the fields, and consider validating the JSON before it reaches the reply step.
- **Field mapping.** Double-check that the Gmail trigger fields referenced downstream (`From`, `Subject`, `snippet`) match what your n8n version emits, and that the OpenAI output path (`output[0].content[0].text`) matches the node's actual response shape after the `simplify` setting.

## Repository structure

```
.
├── README.md
├── LICENSE
├── .gitignore
└── workflow/
    └── customer-support-triage.json
```

## Security

No credentials are stored in the exported workflow — only credential **references** (IDs/names). You'll wire up your own Gmail and OpenAI credentials inside n8n after import. Never commit real API keys or OAuth secrets to this repository.

## License

Released under the [MIT License](LICENSE).

# Customer-Support-Triage
