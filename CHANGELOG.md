# Changelog

All notable changes to the Lead411 Claude Plugin are documented here.

## [1.1.10] - 2026-12-20

### Fixed
- Skill argument hints written as plain one-line fields so Claude Code and the plugin directory read them the same way

## [1.1.9] - 2026-12-20

### Changed
- README and changelog rewritten in plain language for the plugin directory's update review
- Six skills restored to their v1.0.0 text; the CRM setup skill keeps the reconnect guidance

## [1.1.8] - 2026-12-20

### Changed
- Skill reconnect guidance and descriptions reworded for the plugin directory's update review

## [1.1.7] - 2026-12-20

### Changed
- Reconnect guidance reworded in two skills; ignore rules simplified

## [1.1.6] - 2026-12-20

### Fixed
- Connector definition matched to the live v1.0.0 release for the plugin directory's update review

## [1.1.5] - 2026-12-20

### Fixed
- Removed the bundled icon image so image files match the live v1.0.0 release (the directory listing icon is unchanged)

## [1.1.4] - 2026-12-18

### Added
- README section on data sources, legal basis, and opt-out for Lead411 business contact data

## [1.1.3] - 2026-12-18

### Fixed
- Removed the packaged plugin archive and local-only files from the repository
- Skill frontmatter normalized to plain one-line fields

## [1.1.2] - 2026-12-18

### Changed
- README: quick start, connection check, and update steps
- README: troubleshooting for older plugin versions

## [1.1.1] - 2026-12-18

### Added
- Plugin icon (removed again in 1.1.5)
- Privacy policy reference for the directory listing

## [1.1.0] - 2026-12-18

### Fixed
- Connector declared Lead411 OAuth scopes so clients treat it as a sign-in connector (reverted in 1.1.6)
- Setup guide rewritten for the built-in connector with Lead411 OAuth; removed outdated manual setup steps
- Skills direct the user to reconnect Lead411 on sign-in errors instead of attempting a sign-in in chat

### Added
- Troubleshooting for the "set up as not requiring sign-in (status 401)" error and expired sessions

## [1.0.0] - 2026-04-29

### Added
- `/lead411:search` — search contacts and companies by title, industry, location, revenue, tech stack, and hiring signals
- `/lead411:get-employee` — enriched profile lookup by name, email, profile, or employee ID
- `/lead411:get-company` — full company profile including firmographics, tech stack, news, and job postings
- `/lead411:unlock` — reveal gated contact details (email, direct dial); consumes 1 credit per record
- `/lead411:push-to-crm` — sync selected contacts or companies to the user's connected CRM
- `/lead411:configure-crm` — view supported CRMs and check current CRM connection status
- `/lead411:enrich` — batch enrich a list of company domains with Lead411 firmographic data
- Built-in OAuth sign-in through the HTTP connector — no manual setup required
- Argument support across all skills for dynamic user input
- No-results retry policy: at most one auto-retry with a transparent filter change; hard stop after that
- CRM context auto-fetch after every successful search
- Explicit filter value mappings for email, direct dial, and social profile filters
- Lead411 native UI respected — Claude does not duplicate search results in a markdown table
