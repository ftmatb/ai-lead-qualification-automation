# AI Lead Qualification & Follow-up Automation

A locally tested AI-assisted workflow that captures customer inquiries from a Google Form, classifies sales leads, stores their details, and prepares personalized email drafts for human review.

> **Status:** Functional local prototype. Not production-ready or publicly hosted.
>
> <img width="1984" height="950" alt="image" src="https://github.com/user-attachments/assets/6608fccc-2cb9-4092-9b41-ecd45f76e915" />


## What it does

1. **Google Form** collects a customer's name, email address, phone number, and inquiry. Answers are saved in a Google Sheet.
2. **n8n Google Sheets Trigger** detects each new row in the response sheet.
3. **Filter** skips rows that have no name or no email.
4. **Ollama / Qwen 2.5 3B** analyzes the inquiry and returns a lead classification (`Hot`, `Warm`, or `Cold`), reasoning, a German email subject, and a German email body.
5. **Code step** reads the model's answer. If the answer is malformed, it falls back to a safe default draft and marks the lead as `Review`.
6. **Google Sheets** records the inquiry and classification in a `Leads` worksheet.
7. **Gmail** creates a reply **draft** for human review. The workflow does **not** send any email automatically.

Flow: Google Form → Google Sheet → n8n trigger → Filter → Ollama (Qwen 2.5 3B) → Code step → Leads sheet → Gmail draft

## Classification rules

- **Hot:** clear project, near-term timeline, or request for a quote
- **Warm:** interested, but no clear timeline or buying decision
- **Cold:** no clear buying intention

The email prompt forbids promises of calls, appointments, or prices. Every email is a draft that a human reviews before sending.

## Technology

- n8n Community Edition (local workflow automation)
- Docker Desktop (local n8n runtime)
- Ollama with `qwen2.5:3b` (local language model)
- Google Forms, Google Sheets and Gmail
- Google Cloud OAuth credentials

## Demonstrated results

Test inquiries for a fictional solar installation company were processed end to end: the form answer reached the response sheet, n8n classified it, the result was written to the `Leads` sheet, and a German Gmail draft was created. These are **functional tests with sample data**, not security, uptime, or load tests.

## Local environment

n8n runs locally on an Apple Silicon Mac. It is not exposed to the internet. Customers reach only the Google Form, never the n8n interface.

## Configuration overview

The workflow requires:

1. A running n8n instance and a locally accessible Ollama service with `qwen2.5:3b` available.
2. A Google Form linked to a response sheet with the columns `Timestamp`, `Name`, `Email`, `Phone`, and the inquiry question.
3. A second Google Sheet with a `Leads` tab and the columns `Timestamp`, `Name`, `Email`, `Phone`, `Message`, `Classification`, `Reasoning`.
4. Authorized Google Sheets and Gmail credentials in n8n, with the Gmail step set to create a draft.

**Reproducibility note:** Exact Docker networking, OAuth setup, and node mappings depend on the exported n8n workflow and local configuration. They have not been packaged as a complete, independently verified installation guide yet.

## Project files

- `workflow.json`: the n8n workflow, with all credentials, sheet IDs and instance data removed.

## How to import

1. In n8n, create a new workflow, click the **three dots (⋯)**, and choose **Import from file**. Select `workflow.json`.
2. Create your own two Google Sheets: one for the Form responses (linked to your Google Form) and one with a `Leads` tab (columns `Timestamp`, `Name`, `Email`, `Phone`, `Message`, `Classification`, `Reasoning`).
3. In the **Google Sheets Trigger** node, select your own form-responses sheet. In the **Save to Sheet** node, select your own `Leads` sheet.
4. Connect your own credentials: Google Sheets, Google Sheets Trigger, Gmail and Ollama. The file contains none.
5. In the **Lead Form** node, check that the field names match your form's question titles. The inquiry field is read from a question named `How can we help`.
6. Make sure Ollama is running with `qwen2.5:3b` installed, then run **Execute workflow** and submit a test entry in your form.

**Never commit credentials, OAuth client secrets, access tokens, or real customer information.**
## Limitations and next steps

- No public hosting or guaranteed uptime
- A small 3B model can make grammar mistakes, so human review is required
- Gender in greetings is guessed by the model and must be checked
- No verified production security hardening
- No tested backup restoration or incident response process
