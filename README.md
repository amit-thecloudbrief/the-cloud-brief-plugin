# The Cloud Brief Plugin (MCP + Skills)

Official plugin package for [The Cloud Brief](https://thecloudbrief.com), an independent weekly briefing and admin toolkit for Google Workspace and Google Cloud IT administrators.

- **Remote MCP endpoint:** `https://thecloudbrief.com/mcp`
- **Website:** `https://thecloudbrief.com`
- **Privacy Policy:** `https://thecloudbrief.com/privacy`
- **Terms of Service:** `https://thecloudbrief.com/terms`

## What is included

### Public MCP tools (no sign-in required)
- `get_recent_changes`: Google Workspace changes from the last 30 days, filterable by plan and app.
- `get_changes_on_by_default`: Features turning on automatically unless an admin acts, with Admin console setting paths where stated by Google.
- `get_plan_features`: Feature comparison across all 8 Google Workspace plans (Business, Enterprise, Frontline).
- `get_limits`: Gmail, Drive, shared drive, Meet, Calendar, Chat, Groups, and Gemini limits linked to Google documentation.
- `translate_microsoft_365`: Closest Google Workspace equivalents for Microsoft 365 apps, features, and licences.
- `get_gemini_models`: Gemini API and Agent Platform release, shutdown, and retirement dates.
- `check_email_auth`: Live DNS audit for MX, SPF, DKIM, DMARC, MTA-STS, TLS-RPT, and BIMI with Google Workspace fixes.

### Subscriber-only MCP tools (OAuth 2.1 + Sign in with Google)
- `list_issues`: Lists published weekly issues (`admin`, `end_user`, or `all`).
- `get_issue_html`: Returns sanitized, team-shareable Admin HTML or plain-English End-User HTML digests (with optional `org_name` and `helpdesk_email` customization and a short-lived signed download link).

Active subscribers authenticate via OAuth 2.1 with Sign in with Google. Subscribe free at [thecloudbrief.com](https://thecloudbrief.com/#subscribe).

### Workflow skills
- `skills/weekly-admin-rollout`: Prepares an internal IT admin rollout note and a plain-English employee email from the latest weekly issue.
- `skills/email-auth-audit`: Runs `check_email_auth` on a domain and returns prioritized Google Workspace DNS fixes.

## Independence
The Cloud Brief is an independent project and is not affiliated with Google or Microsoft.