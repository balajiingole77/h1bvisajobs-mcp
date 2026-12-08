# H1BVisaJobs MCP Server

Remote MCP server for [H1BVisaJobs](https://h1bvisajobs.com), a job board for people who need H1B sponsorship. Job listings, employer pages and sponsor records are built from US Department of Labor LCA disclosure data for FY2022 to FY2025.

- Endpoint: `https://h1bvisajobs.com/mcp`
- Transport: Streamable HTTP
- Documentation: https://h1bvisajobs.com/mcp
- Official MCP Registry name: `com.h1bvisajobs/h1bvisajobs`

## Tools

- `search_jobs`: find live job listings from employers that sponsor H1B visas
- `get_job`: read one listing with its full description
- `search_employers`: search employers by name
- `get_employer`: read one employer profile
- `search_sponsors`: search DOL LCA sponsor records by employer name or state
- `get_sponsor`: read full LCA sponsor detail
- `get_sponsor_cases`: list recent LCA filings for one sponsor
- `get_role_wage_stats`: LCA wage statistics for 15 job roles
- `get_usage`: show how many free searches are left this month

## Connect

Claude Code:

```bash
claude mcp add --transport http h1bvisajobs https://h1bvisajobs.com/mcp
```

Cursor, VS Code and other clients that support remote MCP:

```json
{
  "mcpServers": {
    "h1bvisajobs": {
      "url": "https://h1bvisajobs.com/mcp"
    }
  }
}
```

## Authentication

Connecting does not require a key or signup. Free use is limited to 15 searches a month. An API key from a paid plan removes the limit. Send it as `Authorization: Bearer <key>`. See [pricing](https://h1bvisajobs.com/pricing).

## Notes

A certified LCA is not a visa approval.

## Contact

info@h1bvisajobs.com
