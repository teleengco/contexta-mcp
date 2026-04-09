# Connecting Contexta to ChatGPT

Contexta can be connected to ChatGPT as a custom MCP connector.

## Prerequisites

- ChatGPT Plus, Team, or Enterprise account
- Developer Mode enabled (Settings → Beta features → Developer Mode)

## Steps

1. Open **ChatGPT → Settings → Connectors**.
2. Click **Add custom connector**.
3. Fill in:
   - **Name:** Contexta
   - **MCP Server URL:** `https://mcp.contexta.cc/mcp`
   - **Authentication:** OAuth (ChatGPT auto-detects the OAuth discovery endpoints)
4. Click **Save**. ChatGPT will open a browser tab for OAuth sign-in.
5. Sign in with your Contexta account and approve the requested scopes.
6. The connector is now available — start a new chat and ask ChatGPT to search or save something in Contexta.

## Example prompts

- _"Save this conversation summary to Contexta under the Acme project."_
- _"What did we decide in the last meeting with the product team?"_
- _"Find all my notes that mention Kubernetes migration."_
- _"Who is working on the billing refactor?"_

## Troubleshooting

- **OAuth discovery fails:** make sure your ChatGPT client is on the latest version. Developer Mode must be enabled.
- **"Permission denied":** confirm you approved all requested scopes during the OAuth flow. You can revoke and re-authorize from ChatGPT → Settings → Connectors.
- **Need to sign out:** remove the connector from Settings → Connectors and re-add it.
