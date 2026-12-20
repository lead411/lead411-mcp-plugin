---
name: lead411-enrich
description: "Batch enrich a list of companies from a CSV or pasted list with Lead411 firmographic and signal data. Use when the user has multiple company domains or names to enrich at once rather than one at a time."
user-invocable: true
argument-hint: CSV file, company list, or company names to enrich
---

# Lead411 Enrich Companies

The company list to enrich is provided in the user's request or as an uploaded file. Batch enrich a list of companies with Lead411 firmographic and signal data.

## Examples

- Lead411 enrich Acme Corp, Stripe, HubSpot
- Lead411 enrich [paste CSV content]
- Lead411 enrich companies from the list above

## Behavior

**When to use this skill vs. others:**
- User has a list/CSV of company domains or names to enrich → this skill (enrich_companies_csv)
- User wants to search for companies by filters (industry, size, etc.) → use Lead411 search
- User wants a single company profile → use Lead411 get-company

**Input parsing — try in this order:**

1. **Structured JSON array (preferred):** Parse the user's input (CSV rows, pasted list, table) into a companies[] array of objects with any available fields:
   Each object can include a domain field and a company_name field, for example one object for Acme Corp and one for Globex.

2. **CSV base64 fallback:** Only use csv_base64 if the companies[] call fails with a file-required error like "Please upload csv/zip file".

**Batch limits:**
- Default maximum: 500 companies per call
- If the user provides more than 500, process the first 500, report the count, and ask explicit confirmation before processing the next batch

**CRM context:**
Call get_configured_crm if CRM context is not already known — the tool description requires it.

## Output format

Present enriched results as a table with available columns:
Company | Domain | Industry | Employees | Revenue | HQ | Tech Signals

After enrichment:
1. Show: X companies enriched, Y not found / insufficient data
2. Highlight any companies with notable signals (e.g., recent funding, hiring surge, tech stack match)
3. Suggest next steps:
   - Lead411 get-company for a deeper profile on any single result
   - Lead411 push-to-crm to sync enriched accounts to CRM
   - Lead411 search to find contacts at these companies

## Constraints
- Never call get_company_info in a loop as a substitute for this tool — that is explicitly wrong for batch use
- Never fabricate enrichment data
- If no company identifiers are provided, ask the user to share the list before calling the tool
- For filter-based company discovery from a CSV, direct the user to Lead411 search instead
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
