---
name: lead411-enrich
description: "Batch enrich a list of companies from a CSV, pasted list, or URL list with Lead411 firmographic and signal data. Use when the user has multiple company domains or names to enrich at once rather than one at a time."
user-invocable: true
argument-hint: [CSV file, list of domains/URLs, or company names to enrich]
---

# Lead411 Enrich Companies

The company list to enrich is provided via "$ARGUMENTS" or as an uploaded file. Batch enrich a list of companies with Lead411 firmographic and signal data.

## Examples

- `/lead411:enrich acme.com, stripe.com, hubspot.com`
- `/lead411:enrich [paste CSV content]`
- `/lead411:enrich companies from the list above`

## Behavior

**When to use this skill vs. others:**
- User has a list/CSV of company URLs or names to enrich → this skill (`enrich_companies_csv`)
- User wants to search for companies by filters (industry, size, etc.) → use `/lead411:search`
- User wants a single company profile → use `/lead411:get-company`

**Input parsing — try in this order:**

1. **Structured JSON array (preferred):** Parse the user's input (CSV rows, pasted list, table) into a `companies[]` array of objects with any available fields:
   ```json
   [
     { "url": "acme.com", "company_name": "Acme Corp" },
     { "linkedin_url": "linkedin.com/company/globex", "company_name": "Globex" }
   ]
   ```
   Each object can include: `url`/`domain`/`website`, `linkedin_url`, `company_name`

2. **CSV base64 fallback:** Only use `csv_base64` if the `companies[]` call fails with a file-required error like `"Please upload csv/zip file"`.

**Batch limits:**
- Default maximum: 500 companies per call
- If the user provides more than 500, process the first 500, report the count, and ask explicit confirmation before processing the next batch

**CRM context:**
Call `get_configured_crm` if CRM context is not already known — the tool description requires it.

## Output format

Present enriched results as a table with available columns:
Company | Domain | Industry | Employees | Revenue | HQ | LinkedIn | Tech Signals

After enrichment:
1. Show: X companies enriched, Y not found / insufficient data
2. Highlight any companies with notable signals (e.g., recent funding, hiring surge, tech stack match)
3. Suggest next steps:
   - `/lead411:get-company` for a deeper profile on any single result
   - `/lead411:push-to-crm` to sync enriched accounts to CRM
   - `/lead411:search` to find contacts at these companies

## Constraints
- Never call `get_company_info` in a loop as a substitute for this tool — that is explicitly wrong for batch use
- Never fabricate enrichment data
- If no company identifiers are provided, ask the user to share the list before calling the tool
- For filter-based company discovery from a CSV, direct the user to `/lead411:search` instead
- If a Lead411 tool returns an authentication error (401, "Authentication required", or an invalid/expired token), stop and ask the user to reconnect Lead411: in Claude Code run `/mcp` → `lead411` → Authenticate (or `claude mcp login lead411`); in Claude Desktop or claude.ai open Settings → Connectors → Lead411 → Connect. Never call login tools or ask for a password or API key in chat
