---
name: lead411-search
description: "Search Lead411 for contacts or companies by title, industry, location, revenue, tech stack, or hiring signals. Use when the user wants to find people or accounts, apply filters, or refine and paginate existing Lead411 search results."
user-invocable: true
argument-hint: keywords, title, industry, location, company name, or filters
---

# Lead411 Search

The user's search criteria is provided in the user's request. Parse it into structured filters and find matching contacts or companies from Lead411.

## Examples

- Lead411 search VP of Sales at SaaS companies in California
- Lead411 search CTOs in Los Angeles with email only
- Lead411 search Head of Engineering at fintech startups 200-500 employees
- Lead411 search marketing directors using HubSpot direct dial only
- Lead411 search Acme Corp contacts

## Behavior

**Determine result type first:**
- User wants people/contacts → use FilterType: resultTypePeople
- User wants companies only → use FilterType: resultTypeCompany
- Mixed or unspecified → use FilterType: resultTypeAll

**Tool selection:**
- Use search_employee_or_company_data as the primary tool — it supports the full filter set (industry, location, revenue, employee size, technology, news signals, hiring signals, company domain/CSV).
- Resolve filter values with the helper tools before searching instead of guessing: search_title_data for job titles, search_location_options for locations, search_technology_data for technologies, search_news_category_data for news categories, get_search_sortby_options for sort options, and the industry keyword helper tool from the tool list for industries.

**Filter mapping from user input:**
| User says | Parameter |
|---|---|
| Job title / role / function | title_keyword |
| Industry | Industry |
| Location (state) | States |
| Location (city/zip) | cityPostal |
| Company name | company_name |
| Company domain | pass as part of company_name or via companies[] array |
| Revenue range | FilterRevenue |
| Employee count | FilterEmployee |
| Technology used | technology_uses_text |
| Currently hiring for role | currently_hiring_title |
| News/trigger event | news_category_source |
| Has direct dial / "direct dial only" / "has phone" | has_direct_dial=has_direct_dial_yes |
| Has email / "only emails" / "valid email" / "email available" | email_filter=peopleResultsEmails |

**CRM context (after every successful search):**
After a successful search call that returns results, check CRM context:
- If crm_context already exists in this conversation → reuse it, do not call again
- If crm_context is not yet known → call get_configured_crm and store the result before responding to the user

This ensures CRM push actions are always ready to offer without an extra round-trip later.

**Follow-up rules (user-initiated only):**
- "also" / "too" → append new filters to the existing search
- "only" / "just" → narrow existing filters
- "actually" / "instead" → replace filters entirely
- Pagination: increment page by 1 per request

## No-results behavior

When the tool returns zero results or an empty list:

1. **Do not retry automatically.** Do not silently change, drop, or loosen any filters and call the tool again on your own.
2. **One optional retry is allowed** — only if there is a single obviously over-restrictive filter (e.g., a very specific city that could reasonably be widened to a state). If you retry, tell the user explicitly what you changed and why before calling the tool.
3. **If the retry also returns zero results — stop.** Do not retry again.
4. Report the outcome clearly:
   > "No results found for [summary of filters]. The search returned 0 matches even after [change made, if retried]."
5. Then offer the user 2-3 actionable suggestions to try next, for example:
   - Broaden a filter (e.g., remove location, widen title)
   - Try a different FilterType (people vs. company)
   - Check if the spelling or industry term might need adjustment

**Never:**
- Loop through multiple filter variations silently
- Remove filters without telling the user
- Invent or assume data to fill gaps in the search

## Output format

The Lead411 search tool renders its own results UI — **do not duplicate it with a markdown table or list**. Do not reformat, restate, or re-render the data the tool already displayed.

After the tool response, only add:
1. A one-line summary (e.g., "Found 24 results for VPs of Sales in California.")
2. 2-3 suggested refinements based on the filters used (e.g., "Narrow to Director level?", "Filter to companies using Salesforce?")
3. Offered next actions: get full profile (Lead411 get-employee), unlock contact details (Lead411 unlock), or push to CRM (Lead411 push-to-crm)

## Constraints
- Never fabricate IDs, emails, or contact data
- Do not manually filter results in chat — always re-call the tool with updated filters
- If required filters are ambiguous, ask the user before calling the tool
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
