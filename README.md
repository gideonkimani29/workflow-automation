# workflow-automation
# HubSpot + Clay + n8n Lead Enrichment Pipeline

Automated lead enrichment and CRM synchronization workflow using **n8n**, **Clay**, and **HubSpot**.

## Overview

This workflow automatically:
- Triggers when a new or updated contact appears in HubSpot
- Sends the contact to **Clay** for deep B2B enrichment (job title, LinkedIn, company tech stack, intent signals, etc.)
- Cleans, scores, and processes the data in n8n
- Updates the contact in HubSpot with enriched data
- Sends a Slack notification to the sales team

---

## 🚀 One-Click Import

[![Import to n8n](https://img.shields.io/badge/Import_to_n8n-FF6B6B?style=for-the-badge&logo=n8n&logoColor=white)](https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_REPO_NAME/main/workflows/hubspot-clay-lead-enrichment.json)

> **Replace** `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub details.

### How to Use After Importing

1. Import the workflow using the button above
2. Set up your credentials:
   - HubSpot
   - Clay (Webhook)
   - Slack (optional)
3. Review and update any fields/filters
4. Activate the workflow
5. Test with a sample contact

---

## Key Features

- Smart filtering to save Clay credits
- ICP / Lead scoring logic
- Data normalization and cleaning
- Personalized outreach snippet generation (using OpenAI)
- Error handling and logging
- Keeps HubSpot as the single source of truth

## Tech Stack

- **n8n** – Automation engine
- **Clay** – B2B data enrichment
- **HubSpot** – CRM
- Slack / OpenAI (optional)

## Screenshots

![Workflow Canvas](screenshots/workflow-canvas.png)

*(Add your screenshot here)*

## More Workflows

- Coming soon...

---

Made with ❤️ for GTM & RevOps teams.
