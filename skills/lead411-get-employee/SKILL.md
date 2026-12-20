---
name: lead411-get-employee
description: "Get an enriched profile for a specific person or list employees at a company. Use when the user wants to deep-dive on a contact before outreach, look up someone by name, email, or employee ID, or see all contacts at a known company."
user-invocable: true
argument-hint: employee name, employee ID, or company ID
---

# Lead411 Get Employee

The person or company to look up is provided in the user's request. Retrieve an enriched employee profile or list contacts at a company.

## Examples

- `Lead411 get-employee Jane Smith at Acme Corp`
- `Lead411 get-employee employees at Salesforce`
- `Lead411 get-employee quick enrich jane.smith@acme.example`

## Behavior

**Tool selection:**
- Full person profile by name, email, or `employee_id` → `get_employee_information`
- Quick person enrichment lookup → `get_employee`
- All employees/contacts at a company with `company_id` → `get_company_employees`
- Both can be combined: list company employees first, then profile a specific person.

**Parameter mapping:**
| User provides | Parameter |
|---|---|
| Employee name | `name` |
| Email address | `email` |
| Employee ID (from prior search) | `employee_id` |
| Company ID (from prior search or `get_company_info`) | `company_id` with `get_company_employees` |

**ID resolution:**
- If `employee_id` or `company_id` is visible in prior search results or conversation context, use it directly — do **not** re-run a search just to obtain an ID that is already available.
- If no identifier is available, ask the user for the name, email, or company before calling.

**Pagination:** Default to `page: 1`; increment `page` for subsequent requests.

## Output Format

**Single employee profile:**
```text
Name:        [Full name]
Title:       [Job title]
Seniority:   [Level]
Department:  [Function]
Company:     [Employer]
Location:    [City, State, Country]
LinkedIn:    [Profile URL if returned by tool, else omit]
Email:       [Work email — if available, else "locked — use lead411-unlock"]
Phone:       [Direct dial — if available, else "locked — use lead411-unlock"]
```

**Company employee list:**
| Name | Title | Seniority | Department | Email Available | Phone Available |
|---|---|---|---|---|---|

After output:
1. If contact details are locked, suggest `lead411-unlock` to reveal them (consumes 1 credit per contact)
2. Suggest `lead411-push-to-crm` if the user is ready to act on this contact
3. Offer `lead411-get-company` if company context would help

## Constraints
- Never fabricate `employee_id`, `company_id`, email, phone, or LinkedIn URLs
- Do not call `get_employee_information` when the user's intent is to unlock gated details — use `lead411-unlock`
- If required input is missing, ask before calling the tool
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (`401`, `Authentication required`, or an invalid/expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
