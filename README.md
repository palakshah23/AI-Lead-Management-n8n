# AI-Powered Lead Management & Enquiry Processing Automation

An end-to-end AI-powered business automation workflow built using **n8n, Google Gemini, JavaScript, Google Sheets, and Gmail**.

This project demonstrates how businesses can automate customer enquiry processing, analyse incoming leads using AI, prioritise enquiries, maintain structured records, and notify sales teams automatically.

## Problem Statement

Businesses often receive multiple customer enquiries through websites and online forms. Manually reviewing each enquiry, identifying its priority, organising customer information, and notifying the sales team can be repetitive and time-consuming.

This workflow automates these initial steps using AI and workflow automation.

## Key Features

- **Customer Enquiry Collection:** Collects customer information through an online form.
- **AI-Powered Analysis:** Uses Google Gemini to analyse customer enquiries.
- **Lead Prioritisation:** Classifies leads as High, Medium, or Low priority.
- **Information Extraction:** Uses JavaScript to extract structured information from AI-generated responses.
- **Automated Data Storage:** Stores customer details and AI analysis in Google Sheets.
- **Email Notifications:** Sends automated sales notifications through Gmail.

## Workflow Architecture

```text
Customer Enquiry Form
        |
        v
Google Gemini AI Analysis
        |
        v
JavaScript Data Extraction
        |
        v
Google Sheets Integration
        |
        v
Gmail Notification
```

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI-powered enquiry analysis |
| JavaScript | Data extraction and structuring |
| Google Sheets | Lead data storage |
| Gmail | Automated email notifications |

## How It Works

1. A customer submits an enquiry through the online form.
2. The submitted information is passed to Google Gemini.
3. Gemini analyses the enquiry and identifies its priority, category, customer requirement, and recommended next action.
4. A JavaScript Code node extracts and structures the AI-generated information.
5. Customer details and AI analysis are stored in Google Sheets.
6. Gmail automatically sends an email notification containing the enquiry details and AI analysis.

## Example AI Analysis

For an enquiry requesting 15 industrial water pumps for a factory in Indore, the workflow can identify:

- **Lead Priority:** High
- **Enquiry Category:** Product Pricing & Availability
- **Customer Requirement:** 15 Industrial Water Pumps
- **Recommended Next Action:** Send a formal quotation and arrange a sales follow-up.

## Setup Instructions

To recreate this workflow:

1. Clone or download this repository.
2. Import the
