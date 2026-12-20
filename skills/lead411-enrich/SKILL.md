---
name: lead411-enrich
description: "Batch enrich a list of companies from a CSV or pasted list with Lead411 firmographic and signal data. Use when the user has multiple company domains or names to enrich at once rather than one at a time."
user-invocable: true
argument-hint: CSV file, company list, or company names to enrich
---

# Lead411 Enrich Companies

The company list to enrich is provided in the user's request or as an uploaded file. Batch enrich a list of companies with Lead411 firmographic and signal data.

## Examples

- `Lead411 enrich Acme Corp, Stripe, HubSpot`
- `Lead411 enrich [paste CSV content]`
- `Lead411 enrich companies from the list above`

## Behavior

**When to use this skill vs. others:**
- List or CSV of company domains/names to enrich → this skill (`enrich_companies_csv`)
- Search for companies by filters (industry, size, etc.) → `lead411-search`
- Single company profile → `lead411-get-company`

**Input parsing — try in this order:**
1. **Structured JSON array (preferred):** Parse the user's input (CSV rows, pasted list, table) into a `companies[]` array of objects:
   ```json
   [
     { "company_name": "Acme Corp", "domain": "acme.example" },
     { "company_name": "Globex", "domain": "globex.example" }
   ]
   ```
2. **CSV base64 fallback:** Only use `csv_base64` if the `companies[]` call fails with a file-required error like `"Please upload csv/zip file"`.

**Batch limits:**
- Default maximum: 500 companies per call.
- If the user provides more than 500, process the first 500, report the count, and ask for explicit confirmation before processing the next batch.

**CRM context:**
Call `get_configured_crm` if `crm_context` is not already known — the tool description requires it.

## Output Format

Present enriched results as a table:
| Company | Domain | Industry | Employees | Revenue | HQ | Tech Signals |
|---|---|---|---|---|---|---|

After enrichment:
1. Show: `X companies enriched, Y not found / insufficient data`
2. Highlight any companies with notable signals (recent funding, hiring surge, tech stack match)
3. Suggest next steps: `lead411-get-company`, `lead411-push-to-crm`, or `lead411-search`

## Constraints
- Never call `get_company_info` in a loop as a substitute for `enrich_companies_csv`
- Never fabricate enrichment data
- If no company identifiers are provided, ask the user to share the list before calling the tool
- For filter-based company discovery from a CSV, direct the user to `lead411-search` instead
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (`401`, `Authentication required`, or an invalid/expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
