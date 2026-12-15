# AI-Powered Lead Management & Enquiry Processing Automation

An end-to-end AI-powered business automation workflow built with **n8n, Google Gemini, JavaScript, Google Sheets, and Gmail**.

This project demonstrates how a business can automate the first stage of customer enquiry handling: collecting enquiries, analysing and prioritising leads, storing structured information, and notifying the sales team.

<details>
<summary><strong>Project at a glance</strong></summary>

- **Status:** Working end-to-end prototype
- **Automation platform:** n8n Cloud
- **AI model:** Google Gemini
- **Output:** Structured lead record in Google Sheets and an email notification

</details>

## Problem Statement

Businesses often receive customer enquiries through websites and online forms. Reviewing each enquiry, identifying its urgency, organising the information, and notifying the right team can involve repetitive manual work.

This workflow automates those initial steps so that sales teams receive an organised summary of each incoming enquiry.

## Key Features

- **Customer enquiry collection:** Captures customer and requirement details through an online form.
- **AI-powered analysis:** Uses Google Gemini to interpret the enquiry.
- **Lead prioritisation:** Classifies enquiries as High, Medium, or Low priority.
- **Structured extraction:** Uses JavaScript to extract the AI analysis into separate fields.
- **Centralised record keeping:** Appends customer details and analysis to Google Sheets.
- **Email notification:** Sends the sales team an email with the enquiry and AI-generated insights.

## Workflow Architecture

```text
Customer Enquiry Form
        |
        v
Google Gemini - AI Lead Analysis
        |
        v
JavaScript - Structured Data Extraction
        |
        v
Google Sheets - Save Lead Record
        |
        v
Gmail - Notify Sales Team
```

## Technology Stack

| Technology | Role in the project |
|---|---|
| n8n Cloud | Connects and orchestrates the workflow steps |
| Google Gemini | Analyses the customer enquiry and generates lead insights |
| JavaScript | Extracts and structures the AI response |
| Google Sheets | Stores customer details and lead analysis |
| Gmail | Sends an automated notification to the sales team |

## How It Works

1. A customer submits the enquiry form with their contact details, company, product or service requirement, and enquiry description.
2. The form submission is passed to a Google Gemini-powered AI chain.
3. Gemini identifies the lead priority, enquiry category, customer requirement, and recommended next action.
4. A JavaScript Code node extracts these four fields from the AI response.
5. The workflow maps the original form details and extracted analysis into a new Google Sheets row.
6. Gmail sends an email notification containing the customer enquiry and AI analysis.

## Example Input

The following is an illustrative example to explain the workflow:

| Field | Example |
|---|---|
| Customer | Alex Morgan |
| Company | Example Manufacturing |
| Product / Service | Industrial water pumps |
| Enquiry | Request for 15 units for a factory in Indore |

## Example AI Analysis

The AI output is converted into structured fields for downstream use.

| Output field | Illustrative result |
|---|---|
| Lead Priority | High |
| Enquiry Category | Product Pricing & Availability |
| Customer Requirement | 15 industrial water pumps for a factory in Indore |
| Recommended Next Action | Prepare a formal quotation with pricing and delivery details, then arrange a sales follow-up |

*The example above is illustrative. Actual classifications and recommendations depend on the submitted enquiry and the model response.*

## Google Sheets Output

Each processed enquiry is stored as a row with the following fields:

| Column | Description |
|---|---|
| Customer Name | Name submitted in the form |
| Email | Customer's email address |
| Product/Service | Requested product or service |
| Enquiry Details | Original enquiry description |
| Company Name | Customer's organisation |
| Date Received | Form submission timestamp |
| Lead Priority | AI-assigned priority |
| Enquiry Category | AI-identified enquiry type |
| Recommended Next Action | Suggested sales action |
| Customer Requirement | Concise extracted requirement |

## Screenshots

Screenshots of the workflow and its outputs can be added here to show the prototype in action.

Suggested screenshots:
- **Workflow overview:** Full n8n workflow showing the connected nodes.
- **Form submission:** The customer enquiry form with sample data (use fictional data).
- **AI analysis / Code output:** Structured output showing the four extracted fields.
- **Google Sheets result:** A sample row containing the customer details and AI analysis.
- **Gmail notification:** The resulting sales notification email.

<!-- Add screenshots to a screenshots/ folder in this repository, then insert them below.
Example:
![n8n workflow overview](screenshots/workflow-overview.png)
-->

## Setup Instructions

1. Download or clone this repository.
2. In your n8n workspace, import the workflow JSON file included in this repository.
3. Create and configure the required credentials in n8n:
   - Google Gemini API credentials
   - Google Sheets account credentials
   - Gmail account credentials
4. Update the Google Sheets node to use your own spreadsheet and confirm the column mappings.
5. Configure the Gmail recipient for the intended sales team inbox.
6. Test the workflow with fictional enquiry data before using it with real submissions.

**Important:** The exported workflow does not provide your account credentials. Each user must connect their own accounts and configure their own spreadsheet and email recipient. Never commit API keys, OAuth tokens, private customer information, or credential files to this repository.

## Project Scope

This is a working prototype that demonstrates automated initial enquiry processing. It does not currently include CRM synchronisation, automatic assignment to individual sales representatives, customer follow-up sequences, or a production deployment configuration.

Before using a workflow like this with real business data, review access permissions, data handling, error handling, and the organisation's security and privacy requirements.

## What I Learned

- Building multi-step workflows in n8n.
- Connecting an LLM to a practical business use case.
- Passing form data dynamically between workflow nodes.
- Parsing AI-generated text into structured JavaScript output.
- Integrating Google Sheets and Gmail into an automated process.
- Understanding how AI-assisted workflow automation can support sales operations.

## Future Improvements

- Integrate with a business website or CRM.
- Add error handling and execution monitoring.
- Support configurable lead categories and prioritisation criteria.
- Add approval-based or rule-based routing to sales teams.

---

Built as a practical project to explore **Generative AI + business process automation**.
