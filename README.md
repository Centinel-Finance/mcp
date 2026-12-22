# Centinel MCP Server

Connect AI assistants and editors to [Centinel](https://www.centinel.finance) — the accounting operations platform for finance teams — through our remote Model Context Protocol (MCP) server.

- **Remote MCP Endpoint (Streamable HTTP):** `https://os.centinel.finance/api/mcp`
- **Authentication:** OAuth 2.0 (Client ID Metadata Document & Dynamic Client Registration; no API key required)
- **Setup Guide:** https://os.centinel.finance/docs/mcp

## Quick Install

### VS Code / GitHub Copilot

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Centinel_MCP-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=centinel&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fos.centinel.finance%2Fapi%2Fmcp%22%7D)

Or add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "centinel": {
      "type": "http",
      "url": "https://os.centinel.finance/api/mcp"
    }
  }
}
```

### Claude, ChatGPT, Cursor, Windsurf, Copilot Studio, Gemini Enterprise, Grok

Add a remote MCP server pointing to:

```
https://os.centinel.finance/api/mcp
```

1. In Centinel, open **Settings → AI clients (MCP)** and enable MCP for your workspace.
2. Add the server URL in your AI client and complete the OAuth sign-in flow.
3. Choose the Centinel workspaces you want to share and select **Allow access**.

## Capabilities

Every tool runs as the signed-in Centinel user with their workspace role and permissions:

### Read & analysis
- **Invoices:** search, count, aggregate, inspect individual supplier invoices, and detect duplicates.
- **Ledger audit:** list audit findings, controls, control runs, ERP sync runs, search journal lines, explain findings, and run what-if checks.
- **Rules & workflows:** find and read GL coding rules, datasets, workflows, versions, and workflow runs.

### Write, publish & send actions (require user confirmation)
- **Coding rules:** create and update GL coding rules (`rule_create`, `rule_update`).
- **Datasets:** create, update, and write rows to workspace datasets (`create_dataset`, `update_dataset`, `write_dataset_rows`).
- **Workflows:** create workflows, draft and publish workflow versions, set triggers, run workflows, preview/apply/cancel workflow write-backs to Centinel or connected ERPs (`create_workflow`, `draft_workflow_version`, `publish_workflow_version`, `set_workflow_triggers`, `run_workflow`, `apply_workflow`, `cancel_workflow_apply`).
- **Support feedback:** send an explicit bug report or feature request to Centinel engineering (`feedback_report`).

## Links

- Documentation: https://os.centinel.finance/docs/mcp
- Website: https://www.centinel.finance
- Privacy Policy: https://www.centinel.finance/privacy
- Terms of Service: https://www.centinel.finance/terms
- Support: support@centinel.finance
