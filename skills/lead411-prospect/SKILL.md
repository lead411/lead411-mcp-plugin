---
name: lead411-prospect
description: "End-to-end prospecting workflow in Lead411: turn an ideal customer profile into resolved filters, search matching contacts or accounts, build a shortlist, and optionally unlock and push confirmed picks to CRM."
user-invocable: true
argument-hint: ideal customer profile, target roles, industry, size, or geography
---

# Lead411 Prospect

Run a structured prospecting workflow based on the ideal customer profile provided in the user's request.

## Examples

- Lead411 prospect VPs of Marketing at mid-market SaaS companies in Texas using HubSpot
- Lead411 prospect Heads of Security at Series B fintech companies hiring engineers

## Behavior

**Step 1 — Clarify ICP if needed:**
Confirm target role, industry, company size, geography, and any tech or hiring signals. If key criteria are missing, ask briefly before searching.

**Step 2 — Resolve filters (never guess):**
Use the Lead411 filter helper tools before calling search_employee_or_company_data: search_title_data, search_location_options, search_technology_data, search_news_category_data, get_search_sortby_options, and the industry keyword helper tool from the tool list.

**Step 3 — Search and shortlist:**
Call search_employee_or_company_data. Also check get_configured_crm once if CRM context is not yet known in this conversation. Summarize the top matches and why they fit the ICP without duplicating the tool's own results UI.

**Step 4 — Optional unlock and CRM push (confirmation required):**
- Ask which contacts the user wants to unlock. Get a separate explicit confirmation (noting 1 credit per contact) before calling unlock_employee_record.
- Ask which contacts or companies to push to CRM. Get a separate explicit confirmation before calling push_to_crm.

## Output format

1. One-line summary of the search results and fit against the ICP
2. Top 3 to 5 recommended picks with brief fit notes
3. Clear prompt asking which picks to unlock or push to CRM

## Constraints
- Never fabricate IDs, contact details, or fit signals
- Never unlock a contact or push to CRM without a separate explicit confirmation from the user for each paid or write action
- Only call tools that appear in the available tool list
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
