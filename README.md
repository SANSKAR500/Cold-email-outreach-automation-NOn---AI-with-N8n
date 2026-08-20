# Cold Email Outreach Automation — No AI (Template-Based)

An n8n workflow that automates personalized cold email outreach to HR contacts using Google Sheets, Google Drive, and Gmail — without using AI or LLM APIs. The workflow reads contact data, validates each lead, selects one of three pre-written email templates, attaches a resume, sends the email, and updates the spreadsheet with the send status and timestamp.

## Project Description

This project demonstrates how n8n can be used to build a practical, low-cost cold outreach automation pipeline without relying on AI services. It is designed for job-search and recruitment outreach workflows where a contact list is maintained in Google Sheets and a resume is stored in Google Drive.

### Key Features

- Reads HR/company contact records from Google Sheets
- Validates email addresses and skips contacts already marked as sent
- Processes contacts sequentially using an n8n loop
- Generates email copy from three predefined templates
- Personalizes the template with the company name
- Adds a short delay between emails for basic rate limiting
- Downloads a resume from Google Drive
- Sends the outreach email through Gmail with the resume attached
- Updates the Google Sheet with `Status = Sent` and a timestamp
- Uses no AI/LLM API, keeping the workflow simple and free of model/API costs

## Workflow

1. **Manual Trigger** – start the workflow by hand (swap for a Schedule Trigger if you want it to run automatically).
2. **Get row(s) in sheet** – reads all rows from your Google Sheet (`Company`, `Email`, `Status`, `Notes` columns expected).
3. **Loop Over Items** – processes contacts one at a time.
4. **If** – skips a row unless:
   - `Email` is not empty
   - `Email` contains `@`
   - `Status` is not already `Sent`
5. **Build Email (No AI)** – a Code node randomly selects one of three hard-coded email templates and fills in the company name.
6. **Wait** – pauses 2 seconds between sends for basic rate limiting.
7. **Download Resume** – pulls the resume PDF from Google Drive to attach.
8. **Send a message** – sends the email via Gmail with the resume attached.
9. **Update row in sheet** – marks the row `Status = Sent` with a timestamp in `Notes`, then loops to the next row.

## Tech Stack

- **n8n** — workflow automation
- **Google Sheets** — contact list and send tracking
- **Google Drive** — resume storage
- **Gmail** — email delivery
- **JavaScript (n8n Code node)** — template selection and personalization

## Requirements

- n8n instance
- Google Sheets OAuth2 credential
- Google Drive OAuth2 credential
- Gmail OAuth2 credential

## Setup

1. **Import** `Cold_Email_Outreach_Automation_NoAI.json` into n8n.
2. **Reconnect credentials** on each node (they were stripped from this file for sharing):
   - `Get row(s) in sheet` and `Update row in sheet` → Google Sheets OAuth2
   - `Download Resume` → Google Drive OAuth2
   - `Send a message` → Gmail OAuth2
3. **Point to your own Google Sheet**:
   - In `Get row(s) in sheet` and `Update row in sheet`, set `documentId` to your sheet's ID and pick the correct tab.
   - Your sheet needs at least these columns: `Company`, `Email`, `Status`, `Notes`.
4. **Point to your own resume file**:
   - In `Download Resume`, set `fileId` to your resume's Google Drive file ID.
5. **Edit the email templates** in the `Build Email (No AI)` node:
   - Replace `[Your Name]`, `[Your Phone]`, and `[Your Email]` with your own contact details.
   - Adjust the background/experience details to match your own story.
6. **Test** with a small sample of rows before running against your full list.

## Repository Files

- `Cold_Email_Outreach_Automation_NoAI.json` — importable n8n workflow
- `workflow_no_ai.png` — workflow diagram
- `README.md` — project documentation

## Notes

- This version is deterministic and free (no LLM API cost), but the three templates will start repeating for large lists.
- Personal identifying details (name, phone, email, spreadsheet/file IDs, credential IDs) have been removed from the workflow for sharing.
- Be mindful of Gmail sending limits and anti-spam best practices when doing outreach at scale.
