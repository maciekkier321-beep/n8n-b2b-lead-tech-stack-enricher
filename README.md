# n8n Workflow: B2B Website Lead & Tech Stack Enricher

Ready-to-import **n8n workflow template** for sales teams, B2B agencies, and growth marketers. Takes any list of company websites or domains, automatically crawls their homepage plus Contact/About/Impressum pages, and extracts business emails, phone numbers, social media profiles, and detected marketing/CMS tech stack.

Powered by the **B2B Website Lead & Tech Stack Enricher** Actor on Apify Store:
https://apify.com/lupik/b2b-lead-tech-enricher

## What this workflow automates
- **Deep Contact Discovery:** Visits up to 2 internal Contact, About, or Impressum pages per domain (`scanContactPages: true`) to pull hidden emails and phone numbers.
- **Tech Stack Detection:** Identifies CMS platforms, analytics tags, chat widgets, and marketing pixels for personalized outreach angles.
- **CRM & Outreach Ready:** The final `IF` node filters domains where at least one email was found, ready to push directly into HubSpot, Pipedrive, Google Sheets, Instantly, or Smartlead.
- **Fast Parallel Processing:** Audits up to 30 company domains concurrently (`maxConcurrency`) with zero headless-browser slowdown.

## Quick Setup (2 Minutes)
1. Download `n8n-b2b-lead-enricher-workflow.json` from this repository.
2. In n8n, go to **Workflows -> Import from File** and select the downloaded JSON.
3. Open the **Enrich B2B Leads via Apify** node and replace `YOUR_APIFY_API_TOKEN` with your Apify API token.
4. Click **Test workflow** to enrich the sample domains (`apify.com`, `stripe.com`, `shopify.com`).

## Pricing
Pay-per-event on Apify: **$0.005 per enriched domain** ($5.00 per 1,000 domains). No extra Apify platform usage fees.
