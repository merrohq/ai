# Merro for AI apps

Build and manage your Merro store from an AI assistant: pages, products, courses and settings.

This repository holds the files that connect an AI app to Merro: a Claude plugin with its marketplace entry, a ChatGPT plugin package and a Gemini CLI extension. Each of them adds the Merro connector, https://mcp.merro.link/mcp, which works on your Merro store only after you sign in with your Merro account (OAuth). The files run no scripts, ship no executables and store no token.

## Install

### Claude

- Claude (web and desktop): open the link; Claude shows Add custom connector (Step 1 of 2) with the address filled in. Click Continue, type Merro if Claude asks for a name, click Add, then Connect and sign in to Merro.

  https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Merro&connectorUrl=https%3A%2F%2Fmcp.merro.link%2Fmcp

- Claude, connector and skill together: Customize > Plugins > Add marketplace, paste this address, install the merro plugin and click Connect.

  https://github.com/merrohq/ai

### Claude Code

- Claude Code: run it in a terminal, then in a session /mcp > merro > Authenticate and sign in to Merro.

  ```sh
  claude mcp add --transport http --scope user merro https://mcp.merro.link/mcp
  ```

- Claude Code (v2.1.292 or later), connector and skill in one command; then /mcp > merro > Authenticate.

  ```sh
  claude plugin install merro --marketplace merrohq/ai
  ```

### ChatGPT

- ChatGPT: Plugins > Add custom MCP server, paste this address as the Server URL, choose OAuth and sign in to Merro; pick Merro with @ in the chat.

  https://mcp.merro.link/mcp

### Gemini CLI

- Gemini CLI (with a paid Gemini API key or a Gemini Code Assist Standard or Enterprise licence): run it in a terminal; the first Merro tool call opens the sign-in in your browser.

  ```sh
  gemini extensions install https://github.com/merrohq/ai
  ```

### Any other app with MCP

- Another app with MCP: add an MCP server (Streamable HTTP) at this address and sign in to Merro when the app asks.

  https://mcp.merro.link/mcp

## What is in this repository

- `.claude-plugin/marketplace.json`: the Claude marketplace, listing the `merro` plugin of `claude-plugin/`.
- `claude-plugin/`: the Claude plugin (the connector entry `.mcp.json` and the Merro skill).
- `chatgpt/`: the ChatGPT plugin package.
- `gemini-extension.json` and `GEMINI.md`: the Gemini CLI extension.
- `install-links.json`: the install paths above, machine-readable.

## Links

- Help: https://merro.link/en/help/connect-an-ai-assistant
- Privacy policy: https://merro.link/en/legal/privacy
- Terms: https://merro.link/en/legal/terms
- Support: support@merro.link

## Licence

MIT, see [LICENSE](LICENSE).
