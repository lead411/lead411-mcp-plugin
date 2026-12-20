# Lead411 Search Filter & Helper Reference

Use the Lead411 filter helper tools before calling `search_employee_or_company_data` so filter values match Lead411's exact taxonomy instead of guessing.

## Filter Helper Tools

| Filter need | Helper tool |
|---|---|
| Job title / role | `search_title_data` |
| State, city, or region | `search_location_options` |
| Technology / software stack | `search_technology_data` |
| Industry / LinkedIn industry keywords | `search_industry_linkedin_keywords` |
| News / trigger event category | `search_news_category_data` |
| Sort order | `get_search_sortby_options` |

## Core Parameter Mapping

| User says | Parameter |
|---|---|
| People / contacts only | `FilterType: "resultTypePeople"` |
| Companies only | `FilterType: "resultTypeCompany"` |
| Mixed or unspecified | `FilterType: "resultTypeAll"` |
| Job title / role / function | `title_keyword` |
| Industry | `Industry` |
| Location (state) | `States` |
| Location (city / zip) | `cityPostal` |
| Company name | `company_name` |
| Company domain | Pass via `company_name` or `companies[]` |
| Revenue range | `FilterRevenue` |
| Employee count | `FilterEmployee` |
| Technology used | `technology_uses_text` |
| Currently hiring for role | `currently_hiring_title` |
| News / trigger event | `news_category_source` |
| Direct dial only / has phone | `has_direct_dial="has_direct_dial_yes"` |
| Valid email / email available | `email_filter="peopleResultsEmails"` |

## LinkedIn & Profile Signals

- When the user asks for LinkedIn industry categories or LinkedIn-style industry keywords, resolve them with `search_industry_linkedin_keywords` before searching.
- Do not fabricate LinkedIn URLs; only display a LinkedIn profile URL if returned by a Lead411 tool.
