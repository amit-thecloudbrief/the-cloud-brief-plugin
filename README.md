# The Cloud Brief MCP Server and Plugin

Official MCP server configuration, plugin package, and skills for [The Cloud Brief](https://thecloudbrief.com), a read-only Google Workspace admin MCP server with 7 public tools plus 2 OAuth 2.1 subscriber tools.

- **Remote MCP endpoint (Streamable HTTP):** `https://thecloudbrief.com/mcp`
- **MCP documentation:** `https://thecloudbrief.com/mcp-docs`
- **Claude Directory:** `https://claude.ai/directory/the-cloud-brief`
- **Website:** `https://thecloudbrief.com`
- **Privacy Policy:** `https://thecloudbrief.com/privacy`
- **Terms of Service:** `https://thecloudbrief.com/terms`
- **Contact:** `amit@thecloudbrief.com`

## Quick Connect (`mcp.json`)

The Cloud Brief runs as a hosted remote MCP server over Streamable HTTP. No local installation or API key is required for the 7 public tools.

Add the following to your MCP client configuration (`mcp.json`, `.mcp.json`, or equivalent):

```json
{
  "mcpServers": {
    "the-cloud-brief": {
      "type": "streamable-http",
      "url": "https://thecloudbrief.com/mcp"
    }
  }
}
```

For clients that use `url` without `type`:

```json
{
  "mcpServers": {
    "the-cloud-brief": {
      "url": "https://thecloudbrief.com/mcp"
    }
  }
}
```

You can also connect directly from the [Claude Directory listing](https://claude.ai/directory/the-cloud-brief) or inspect full client setup instructions at [thecloudbrief.com/mcp-docs](https://thecloudbrief.com/mcp-docs).

## Included MCP Tools (9 Total)

### Public read-only tools (7 tools, no sign-in required)
- `check_email_auth`: Live DNS audit for MX, SPF, DKIM, DMARC, MTA-STS, TLS-RPT, and BIMI with Google Workspace fixes.
- `get_plan_features`: Feature comparison across all 8 Google Workspace plans (Business, Enterprise, Frontline).
- `get_changes_on_by_default`: Features turning on automatically unless an admin acts, with Admin console setting paths where stated by Google.
- `get_limits`: Gmail, Drive, shared drive, Meet, Calendar, Chat, Groups, and Gemini limits linked to official Google documentation.
- `translate_microsoft_365`: Closest Google Workspace equivalents for Microsoft 365 apps, features, and licenses.
- `get_gemini_models`: Gemini API and Agent Platform release, shutdown, and retirement dates.
- `get_recent_changes`: Google Workspace changes from the last 30 days, filterable by plan and app.

### Subscriber-only tools (2 tools, OAuth 2.1 + Sign in with Google)
- `list_issues`: Lists published weekly issues (`admin`, `end_user`, or `all`).
- `get_issue_html`: Returns sanitized, team-shareable Admin HTML or plain-English End-User HTML digests (with optional `org_name` and `helpdesk_email` customization and a short-lived signed download link).

Active subscribers authenticate via OAuth 2.1 with Sign in with Google. Subscribe free at [thecloudbrief.com](https://thecloudbrief.com/#subscribe).

## Workflow Skills
- `skills/weekly-admin-rollout`: Prepares an internal IT admin rollout note and a plain-English employee email from the latest weekly issue.
- `skills/email-auth-audit`: Runs `check_email_auth` on a domain and returns prioritized Google Workspace DNS fixes.

## Independence
The Cloud Brief is an independent project and is not affiliated with Google or Microsoft.
