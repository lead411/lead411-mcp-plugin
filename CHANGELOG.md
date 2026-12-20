# Changelog

All notable changes to the Lead411 Claude Plugin are documented here.

## [1.1.6] - 2026-12-20

### Fixed
- Directory update policy: matched `.mcp.json` to the live `v1.0.0` server definition so automated review can approve the update (OAuth discovery continues via the MCP server's standard metadata)

## [1.1.5] - 2026-12-20

### Fixed
- Directory update policy: removed bundled icon asset so image files match the live `v1.0.0` release (listing icon is managed in the directory portal)

## [1.1.4] - 2026-12-18

### Added
- README: added Data Sources, Legal Basis & Opt-Out section detailing Lead411's B2B contact data sources, legal basis (GDPR legitimate interests / applicable privacy laws), and opt-out/removal channels (`https://www.lead411.com/your-privacy-choices` and `support@lead411.io`)

## [1.1.3] - 2026-12-18

### Fixed
- Directory validation: removed the packaged `.plugin` archive and local Claude settings file from the repository
- Skill frontmatter normalized to plain `key: value` lines (no bracket lists or quoted values), so Claude Code and the directory read it the same way
- CHANGELOG no longer references image file paths

## [1.1.2] - 2026-12-18

### Changed
- README: quick start, "Verify the connection" and "Updating the plugin" sections
- README: local testing uses a real path placeholder (`/path/to/lead411_claude_plugin`) instead of a non-existent folder name
- README: troubleshooting for stale plugin versions

## [1.1.1] - 2026-12-18

### Added
- Plugin icon (512×512 PNG)
- Privacy policy URL (`privacyPolicyUrl`) pointing to https://www.lead411.com/privacy-policy/

## [1.1.0] - 2026-12-18

### Fixed
- Connector now declares Lead411 OAuth scopes (`lead411.mcp.read lead411.mcp.write`) in `.mcp.json`, so clients treat it as a sign-in connector
- Installation guide rewritten for the native HTTP connector with Lead411 OAuth; removed outdated `mcp-remote`, `claude mcp add --config`, and `cp -r .claude/` steps
- Skills now direct the user to reconnect Lead411 on authentication errors instead of attempting a login in chat

### Added
- Troubleshooting for the "set up as not requiring sign-in … (status 401)" connector error, expired sessions, and Claude Code sign-in

## [1.0.0] - 2026-04-29

### Added
- `/lead411:search` — search contacts and companies by title, industry, location, revenue, tech stack, and hiring signals
- `/lead411:get-employee` — enriched profile lookup by name, email, LinkedIn URL, or employee ID
- `/lead411:get-company` — full company profile including firmographics, tech stack, news, and job postings
- `/lead411:unlock` — reveal gated contact details (email, direct dial); consumes 1 credit per record
- `/lead411:push-to-crm` — sync selected contacts or companies to the user's connected CRM
- `/lead411:configure-crm` — view supported CRMs and check current CRM connection status
- `/lead411:enrich` — batch enrich a list of company domains or URLs with Lead411 firmographic data
- Native OAuth flow via `.mcp.json` HTTP type — no API key setup required
- `$ARGUMENTS` support across all skills for dynamic user input
- No-results retry policy: at most one auto-retry with a transparent filter change; hard stop after that
- CRM context auto-fetch after every successful search
- Explicit filter value mappings for email, direct dial, and LinkedIn filters
- Lead411 native UI respected — Claude does not duplicate search results in a markdown table
