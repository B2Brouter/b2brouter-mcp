# B2Brouter MCP Server

Official remote **Model Context Protocol (MCP)** server for [B2Brouter](https://www.b2brouter.net/), the European platform for electronic invoicing, Peppol and tax reporting.

Connect your B2Brouter account to Claude or to any MCP client. Then ask about your invoices, tax reports and figures in your own words.

This repository holds documentation and the registry manifest (`server.json`) only. The server is hosted by B2Brouter. There is nothing to install or run.

- **Endpoint:** `https://app.b2brouter.net/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.0. You sign in with your B2Brouter user. No API key.
- **Access:** read-only. Every tool declares `readOnlyHint: true` and `destructiveHint: false`.

## Requirements

- A B2Brouter account with an **active paid subscription**. Free accounts cannot connect.
- The **Professional plan or higher** for the invoice, tax report and financial summary tools.
- In Claude, any plan, including the free plan.

See [pricing](https://www.b2brouter.net/global/pricing/) and the [connector requirements](https://docs.b2brouter.net/en/user-guide/connect/mcp/#before-you-start).

## Connect

### Claude (web, desktop and mobile)

1. Open the connector in the Claude directory: [claude.ai/directory/b2brouter](https://claude.ai/directory/b2brouter).
2. Click **Connect**, sign in to B2Brouter and authorize access.

Full guide: [B2Brouter connector for Claude](https://docs.b2brouter.net/en/user-guide/connect/mcp-claude/).

### Claude Code

```bash
claude mcp add --transport http b2brouter https://app.b2brouter.net/mcp
```

Then run `/mcp` inside Claude Code to sign in to B2Brouter and authorize access.

### Other MCP clients

Add `https://app.b2brouter.net/mcp` as a remote (Streamable HTTP) server. The client finds the OAuth server on its own and opens the B2Brouter login. The client must support OAuth for remote MCP servers.

## Tools

All tools are read-only. They see only the accounts and sections that your B2Brouter user can already see.

Accounts and figures:

- `list_accounts`: the B2Brouter accounts you are a member of.
- `account_financial_summary`: income and expense totals, pending and past-due amounts, monthly cash flow, top contacts and invoice counts by state, for a date range.

Invoices:

- `list_invoices`: search issued or received invoices by number, date, state, contact or amount.
- `show_invoice`: the full invoice, with lines, taxes and delivery state.
- `validate_invoice`: whether the invoice is valid, with its XSD, Schematron and model errors.

Tax reports:

- `list_tax_reports`: the account's tax authority filings, with their state and error code. You can filter, for example, the reports that the authority rejected.
- `get_tax_report`: one filing in full, with the authority's answer and its rejection messages.

Supported tax reports: Verifactu, TicketBAI and SII (Spain), SDI (Italy), KSeF (Poland), DGFiP (France), ZATCA (Saudi Arabia) and MyInvois (Malaysia).

Directory and documentation:

- `directory_lookup`: how to send documents to a company, from its tax identifier: channel (Peppol, FACe, Chorus Pro, SDI...), document types and routing codes. Limited to a daily number of lookups per user.
- `knowledge_index`: where the official B2Brouter documentation is published. The assistant must be able to read web pages to use it.
- `knowledge_document`: the same as `knowledge_index`. Kept for clients that already use it.

## Example prompts

- "Which B2Brouter accounts do I have?"
- "Which invoices are overdue this month, and how much is pending?"
- "Which invoices have validation errors, and what must I fix?"
- "Which Verifactu reports did the tax agency reject this week, and why?"
- "How do I send invoices to the company with tax ID ESB12345678?"

## Security and privacy

- **Read-only.** The server cannot create, change, send or delete invoices, tax reports or account settings.
- **Your permissions.** The server applies your B2Brouter user's roles and your plan on every call.
- **No API keys.** You sign in with OAuth. You can revoke access at any time in B2Brouter, under **Profile → Authorized applications**.
- **Activity log.** You can see every MCP request in the same place, under **Your MCP requests**.

More details: [connector security](https://docs.b2brouter.net/en/user-guide/connect/mcp-security/).

## Links

- [Product page](https://www.b2brouter.net/global/claude-mcp/)
- [Connector documentation](https://docs.b2brouter.net/en/user-guide/connect/mcp/)
- [Tool reference](https://docs.b2brouter.net/en/user-guide/connect/mcp-tools/)
- [Developer portal and API](https://developer.b2brouter.net/)
- [Privacy policy](https://www.b2brouter.net/global/privacy-policy/)
