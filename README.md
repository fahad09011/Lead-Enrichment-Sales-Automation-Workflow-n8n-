# 🚀 Lead Enrichment & Sales Automation Workflow (n8n)

An end-to-end Lead Enrichment and Sales Automation workflow built with **n8n** that automates lead qualification, CRM management, sales notifications, PDF report generation, and meeting scheduling.

This workflow simulates a real-world B2B sales pipeline used by businesses to process incoming leads efficiently while reducing manual effort.

---

## 📌 Overview

When a lead submits a contact form, the workflow automatically:

- Validates the email address
- Verifies the email using Hunter.io
- Enriches company information
- Checks if the customer already exists
- Calculates a lead score
- Routes leads into High, Medium, or Low priority
- Requests manager approval for Medium priority leads
- Generates a professional PDF report
- Updates Airtable CRM
- Logs activities in Google Sheets
- Schedules meetings using Google Calendar
- Sends confirmation emails
- Notifies the sales team through Slack

---

# 🏗 Workflow Architecture

```text
Lead Form
    │
    ▼
Email Validation
    │
    ▼
Hunter Email Verification
    │
    ▼
Company Enrichment
    │
    ▼
Search Airtable CRM
    │
    ▼
Lead Scoring
    │
    ▼
Priority Routing
 ┌────┴─────────────┐
 │                  │
 ▼                  ▼
High             Medium
 │                  │
 │          Slack Approval
 │                  │
 │        ┌─────────┴─────────┐
 │        │                   │
 ▼        ▼                   ▼
Approved  Rejected          Log Result
 │
 ▼
Generate PDF
 │
 ▼
Upload to Google Drive
 │
 ▼
Create Calendar Event
 │
 ▼
Send Customer Email
 │
 ▼
Slack Notification
```

---

# ✨ Features

- Contact Form Processing
- Business Email Validation
- Hunter.io Email Verification
- Company Enrichment
- Existing Customer Detection
- Lead Scoring System
- High / Medium / Low Lead Routing
- Slack Sales Notifications
- Sales Manager Approval Process
- Airtable CRM Integration
- Google Sheets Logging
- Google Docs PDF Generation
- Google Drive File Storage
- Google Calendar Meeting Scheduling
- Gmail Notifications

---

# 🧠 Lead Qualification Logic

The workflow calculates a lead score using multiple business rules.

Example scoring factors include:

| Criteria | Score |
|----------|-------|
| Business Email | +25 |
| Verified Email | +20 |
| Existing Customer | +15 |
| Company Size | +15 |
| Requested Service | +10 |
| Company Enrichment Success | +15 |

Lead priorities:

| Score | Priority |
|--------|----------|
| 80 – 100 | High |
| 50 – 79 | Medium |
| 0 – 49 | Low |

---

# 📄 Generated Documents

The workflow automatically generates a professional Lead Report containing:

- Customer Information
- Company Information
- Email Verification Status
- Lead Score
- Priority
- Sales Recommendation
- Meeting Information

The PDF is uploaded to Google Drive for future reference.

---

# 📂 Repository Structure

```text
lead-enrichment-automation/
│
├── README.md
├── LICENSE
│── Lead-Enrichment.json
└── sample-data/
    └── sample_data_lead_enrichment.json
```

---

# 🛠 Technologies Used

- n8n
- Hunter.io API
- Airtable
- Google Sheets
- Google Docs
- Google Drive
- Gmail
- Google Calendar
- Slack

---

# 🔄 Workflow Steps

## 1. Lead Submission

Customer submits the lead form.

---

## 2. Email Validation

Checks:

- Required fields
- Email format

Invalid emails are logged.

---

## 3. Hunter Verification

Verifies:

- Deliverability
- Disposable email
- SMTP validation
- Business email

---

## 4. Company Enrichment

Retrieves company information such as:

- Industry
- Employee Count
- Company Description
- Country
- Website

---

## 5. CRM Lookup

Searches Airtable to determine whether the lead already exists.

---

## 6. Lead Scoring

Calculates a lead score based on predefined business rules.

---

## 7. Priority Routing

High Priority

- CRM Update
- PDF Generation
- Meeting Scheduling
- Customer Email
- Slack Notification

Medium Priority

- Manager Approval via Slack
- Continue only if approved

Low Priority

- Log Lead
- CRM Update

---

## 8. PDF Generation

Creates a professional Lead Qualification Report using Google Docs.

---

## 9. Meeting Scheduling

Automatically creates a Google Calendar event and emails the customer.

---

## 10. Notifications

Sales team receives Slack notifications.

Customer receives:

- Confirmation Email
- Meeting Details
- PDF Report

---

# 🔐 Credentials Required

Create credentials for:

- Google Sheets
- Google Drive
- Google Docs
- Gmail
- Google Calendar
- Airtable
- Hunter.io
- Slack

## Hunter.io Setup

1. Create a Hunter.io account.
2. Generate an API key.
3. Open the **Company Enrichment** HTTP Request node.
4. Replace:
YOUR_HUNTER_API_KEY
with your own Hunter API key.
---

# ⚙ Environment Variables

```text
HUNTER_API_KEY=*******

AIRTABLE_TOKEN=*******

SLACK_BOT_TOKEN=******

GOOGLE_OAUTH=*********

GOOGLE_DRIVE=*********

GOOGLE_DOCS=**********
```

---

# 📸 Screenshots

Add screenshots here.

- Workflow Canvas
- <img width="797" height="335" alt="image" src="https://github.com/user-attachments/assets/4dd7aa5f-b2f8-4cfa-a79b-5d934aa08ebc" />

- Slack Notification
- <img width="1324" height="610" alt="image" src="https://github.com/user-attachments/assets/5fb917cf-2b3f-41f5-ace3-e9d08750a6b6" />

- Confirmation Email
<img width="955" height="440" alt="image" src="https://github.com/user-attachments/assets/f968337a-6ed1-4526-b23f-cd6d0bc46cb5" />


---

# 🚀 Future Improvements

- CRM Analytics Dashboard
- Multi-user Assignment
- Automatic Follow-up Sequences
- Error Notification Workflow
- Retry Logic

---

# 📚 Learning Outcomes

This project demonstrates:

- Workflow Automation
- API Integration
- CRM Automation
- Lead Qualification
- Conditional Logic
- Human Approval Workflows
- Document Generation
- Business Process Automation

---

# 📄 License

MIT License

---

# 👨‍💻 Author

**Muhammad Fahad**

GitHub: https://github.com/fahad09011

LinkedIn: https://www.linkedin.com/in/mian-fahad-2390132ba/
