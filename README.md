# AI Sales Insights & Email Automation (n8n)

A conversational **AI data analyst** built in [n8n](https://n8n.io). You chat with it in plain English, it reads your sales data from a Google Sheet, answers your question, and can email the insight to you on request.

![n8n](https://img.shields.io/badge/built%20with-n8n-EA4B71)
![OpenAI](https://img.shields.io/badge/LLM-gpt--5--mini-412991)
![Google Sheets](https://img.shields.io/badge/data-Google%20Sheets-34A853)
![Gmail](https://img.shields.io/badge/delivery-Gmail-D14836)

---

## What it does

1. You open the n8n chat widget and ask a question about your sales data, for example *"Which product made the most revenue?"*
2. An **AI Agent** decides what it needs, calls the **Google Sheets** tool to read the rows, and works out the answer.
3. It replies in the chat.
4. If you ask, for example *"Email me that summary"*, the agent writes the message itself and sends it through the **Gmail** tool.

No code is needed to run it. The whole project is one n8n workflow, exported as `workflow.json`.

## Architecture

```mermaid
flowchart LR
    U(["User"]) -->|"chat message"| T["When chat message received<br/>(Chat Trigger)"]
    T --> A{{"AI Agent"}}
    M["OpenAI Chat Model<br/>gpt-5-mini"] -. "language model" .-> A
    S["Simple Memory<br/>last 10 interactions"] -. "memory" .-> A
    G["Google Sheets tool<br/>Get row(s) in sheet"] -. "tool" .-> A
    E["Gmail tool<br/>Send a message"] -. "tool" .-> A
    A -->|"reply"| U
```

The agent is the only node on the main path. The model, memory and the two tools plug into it, and the agent decides at run time which tool to call.

## Workflow components

| Node | n8n node type | Role | Key settings |
|---|---|---|---|
| **When chat message received** | Chat Trigger | Entry point. Hosts the chat widget and passes each message to the agent. | Public chat enabled; response mode `lastNode` (the reply is the agent's final output); greeting: *"Hi there! My name is vallabh. I am your data analyst how can I help you"* |
| **AI Agent** | AI Agent | Reasons about the question, picks tools and writes the answer. | Default options (no custom system prompt yet) |
| **OpenAI Chat Model** | OpenAI Chat Model | The language model behind the agent. | Model `gpt-5-mini`; OpenAI credential required |
| **Simple Memory** | Window Buffer Memory | Keeps conversation context so follow-up questions work. | Context window length `10` |
| **Get row(s) in sheet in Google Sheets** | Google Sheets Tool | Lets the agent read the sales data. | Operation: Get row(s); document: your Google Sheet; sheet: `Sheet1` (`gid=0`) |
| **Send a message in Gmail** | Gmail Tool | Lets the agent email an insight. | Operation: Send a message; subject `Data insight`; fixed recipient; **message body is written by the agent** (`$fromAI('Message')`) |

## Example prompts

These depend on what your sheet contains. The agent can only answer from the rows it reads.

- "Give me a summary of the sales data."
- "Which product or region performs best?"
- "What are the top 5 rows by revenue?"
- "Email me the three most important insights."
- Follow-ups such as "Now break that down by month" work because of the memory node.

## Getting started

### Prerequisites

- An n8n instance (n8n Cloud or self-hosted) with the AI Agent / LangChain nodes available
- An OpenAI API credential
- A Google account for Google Sheets and Gmail (OAuth2 credentials in n8n)
- A Google Sheet with your sales data

### Setup

1. **Import the workflow.** In n8n choose *Workflows → Import from file* and select `workflow.json`.
2. **Add credentials.** Create or select credentials for **OpenAI**, **Google Sheets OAuth2** and **Gmail OAuth2**, and attach them to the matching nodes.
3. **Point it to your data.** Open the *Get row(s) in sheet* node and select your own spreadsheet and sheet tab. The exported file contains a placeholder (`YOUR_SHEET_ID`), so select your own sheet. To try it quickly, import `sample-data/sales_sample.csv` into a new Google Sheet (*File → Import*) and use that.
4. **Set the recipient.** Open the *Send a message in Gmail* node and change *Send To* to your own address. The exported file contains a placeholder address (`your-email@example.com`).
5. **Test.** Click *Open chat* in the editor and ask a question about your data.
6. **Activate** the workflow only after reading the security notes below.

### Expected data layout

The agent reads whatever is in the sheet, so keep it clean:

- Row 1 holds clear column headers
- One record per row, with no merged cells or blank spacer rows
- Consistent formats for dates and numbers

A ready-made example is included in [`sample-data/sales_sample.csv`](sample-data/sales_sample.csv) (60 rows of synthetic data, not real sales). Its layout:

| Date | Product | Region | Units | Revenue |
|---|---|---|---|---|
| 2026-01-03 | Laptop | North | 12 | 660000 |
| 2026-01-05 | Monitor | South | 3 | 42000 |
| 2026-01-09 | Laptop | North | 10 | 550000 |

## Security notes

- **The chat trigger is public.** In the exported file the chat is set to public. Once the workflow is active, anyone with the chat URL can make the agent read your sheet and send emails from your Gmail account. Turn *Make Chat Publicly Available* off or add authentication before activating.
- **Sheet access.** Share the Google Sheet only with the account used in n8n. Do not leave it open to anyone with the link if the data is sensitive.
- **Fixed recipient.** Emails always go to the address set in the Gmail node, which limits where data can be sent. Keep it that way.
- **Credentials.** The exported JSON stores only references to credentials, not secrets. Never commit API keys, and replace personal email addresses and sheet links before sharing your own fork.

## Known limitations

- **No system prompt.** The agent runs with default instructions, so the "data analyst" behaviour comes only from the greeting. A system prompt would make answers and emails more consistent.
- **Chat-driven, not scheduled.** Emails are sent only when a user asks for them. There is no schedule trigger yet.
- **Sheet reading uses default settings.** The Sheets tool has no filters and does not enable *Return All*. Depending on your n8n version, large sheets may only be partly read. Enable *Return All* or add filters for bigger datasets.
- **LLM calculations are not guaranteed.** The model does the arithmetic itself, so verify important numbers against the sheet.
- **Memory is not persistent.** Simple Memory lives inside n8n and does not survive restarts.

## Roadmap

- [ ] Add a system prompt: role, answer format, rules for when to send email
- [ ] Add a schedule trigger for an automatic weekly sales digest
- [ ] Format emails as clean HTML with a short summary and key figures
- [ ] Add filters or a lookup step so large sheets are handled reliably
- [ ] Add screenshots of the workflow canvas, a chat session and a sample email

## Tech stack

n8n · OpenAI `gpt-5-mini` · n8n AI Agent (LangChain) nodes · Google Sheets API · Gmail API

## Repository structure

```
.
├── workflow.json              # Exported n8n workflow (import this into n8n)
├── sample-data/
│   └── sales_sample.csv       # Synthetic sales data for testing
└── README.md
```

## Author

**Vallabh Tupe** · [@vallabhtupework-lang](https://github.com/vallabhtupework-lang)
