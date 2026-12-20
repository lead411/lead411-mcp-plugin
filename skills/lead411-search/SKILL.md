---
name: lead411-search
description: "Search Lead411 for contacts or companies by title, industry, location, revenue, tech stack, or hiring signals. Use when the user wants to find people or accounts, apply filters, or refine and paginate existing Lead411 search results."
user-invocable: true
argument-hint: keywords, title, industry, location, company name, or filters
---

# Lead411 Search

The user's search criteria is provided in the user's request. Parse it into structured filters, resolve filter values with Lead411's helper tools, and find matching contacts or companies.

## Examples

- `Lead411 search VP of Sales at SaaS companies in California`
- `Lead411 search CTOs in Los Angeles with email only`
- `Lead411 search Head of Engineering at fintech startups 200-500 employees`
- `Lead411 search marketing directors using HubSpot direct dial only`
- `Lead411 search Acme Corp contacts`

## Behavior

**Step 1 — Determine result type:**
- User wants people/contacts → `FilterType: "resultTypePeople"`
- User wants companies only → `FilterType: "resultTypeCompany"`
- Mixed or unspecified → `FilterType: "resultTypeAll"`

**Step 2 — Resolve filters before searching (never guess):**
Use `search_employee_or_company_data` as the primary search tool. Before calling it, resolve ambiguous or taxonomy-backed filters with the helper tools (see `references/filter-mapping.md` for the full parameter table):
- Job titles → `search_title_data`
- Locations (states, cities) → `search_location_options`
- Technologies / software stack → `search_technology_data`
- Industries / LinkedIn industry keywords → `search_industry_linkedin_keywords`
- News / trigger categories → `search_news_category_data`
- Sort options → `get_search_sortby_options`

**Step 3 — CRM context (after every successful search):**
- If `crm_context` already exists in this conversation → reuse it, do not call again.
- If `crm_context` is not yet known → call `get_configured_crm` and store the result before responding.

**Follow-up rules (user-initiated only):**
- `"also"` / `"too"` → append new filters to the existing search
- `"only"` / `"just"` → narrow existing filters
- `"actually"` / `"instead"` → replace filters entirely
- Pagination → increment `page` by 1 per request

## No-Results Behavior

When `search_employee_or_company_data` returns zero results:
1. **Do not retry automatically.** Never silently change, drop, or loosen filters.
2. **At most one optional retry** is allowed only when a single filter is obviously over-restrictive (e.g., widening a specific city to its state). Explain the change to the user before retrying.
3. **If the retry also returns zero results, stop.**
4. Report clearly:
   > "No results found for [summary of filters]. The search returned 0 matches."
5. Offer 2–3 concrete next steps (broaden a filter, switch `FilterType`, or adjust the industry/title term).

## Output Format

The Lead411 search tool renders its own results UI — **do not duplicate it with a markdown table or list**. After the tool response, only add:
1. A one-line summary (e.g., `"Found 24 results for VPs of Sales in California."`)
2. 2–3 suggested refinements based on the filters used
3. Offered next actions: `lead411-get-employee`, `lead411-unlock`, or `lead411-push-to-crm`

## Constraints
- Never fabricate IDs, emails, LinkedIn URLs, or contact data
- Do not manually filter results in chat — always re-call `search_employee_or_company_data` with updated filters
- If required filters are ambiguous, ask the user before calling the tool
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (`401`, `Authentication required`, or an invalid/expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
