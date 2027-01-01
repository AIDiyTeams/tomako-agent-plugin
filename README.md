# Tomako

Tomako is an AI CMO for software founders and small teams. It finds growth opportunities in SEO, GEO, social and creator outreach, then does the work.

## Gemini CLI

1. Install with `gemini extensions install https://github.com/AIDiyTeams/tomako-agent-plugin`. Review the requested permissions. If you already have version 1.0.0, use `gemini extensions update tomako` and accept the new server if prompted.
2. Start a new Gemini CLI session. Version 1.1.0 includes the brief skill and the Tomako MCP server. No manual server settings are needed. If prompted to connect, run `/mcp auth tomako` in Gemini CLI. Sign in on tomako.ai, select a product and review the access request. The sign-in callback returns to localhost on this computer.
3. Use `/mcp list` to check the connection, then ask “Which Tomako product is connected?” If you previously added a server named tomako yourself, check which configuration is active before connecting.

If the CLI reports that the domain resolves to a private or reserved address, switch to a network that resolves public domains normally. Keep the CLI’s network protections enabled.

## Try a product brief

Ask “Use Tomako to draft a launch brief for the connected product. Keep it in this chat.” With no account connected, supply your own notes for a local draft. A local draft has no access to your Tomako workspace.

## Connect in other clients

Use a Tomako account with an existing product. In an MCP client supporting Streamable HTTP and OAuth client ID metadata documents (CIMD), add `https://tomako.ai/api/mcp`. Sign in on tomako.ai, select the intended product and choose basic access. Never paste credentials into a prompt. Client authentication support varies. If sign-in fails, leave the workspace disconnected.

[Add the MCP server to Kiro](https://kiro.dev/launch/mcp/add?name=tomako&config=%7B%22url%22%3A%22https%3A%2F%2Ftomako.ai%2Fapi%2Fmcp%22%7D). Verify the destination and sign in if supported.

Ask “Which Tomako product is connected, and who is it for?” Compare the result with your product profile. To save a draft, ask “Save this brief to Tomako.” Check the document in Tomako. Only documents created through this connection can be read back through it.

## Other install options

[Direct installation for Codex CLI and Antigravity CLI](https://github.com/AIDiyTeams/tomako-agent-plugin/tree/install-v1#install-directly) includes both the brief skill and the remote MCP configuration. Sign-in is separate.

For other skill clients, install `skills/tomako-brief` following the client’s documentation. A standalone skill does not connect the MCP server.

## Data and access

The connected client receives product information you request. When you request a save, the document title and content go to Tomako. No API keys are bundled. Disconnect access in Tomako when it is no longer needed.

[Privacy](https://tomako.ai/privacy-policy) · [Terms](https://tomako.ai/terms-of-service) · [Support](https://tomako.ai/contact)

## Network access

The only configured server is `https://tomako.ai/api/mcp`. OAuth uses Tomako's [authorization server metadata](https://tomako.ai/.well-known/oauth-authorization-server). Use the browser sign-in flow and the basic access option for this example. The plugin has no executable hooks or bundled runtime.

## License

Copyright © 2027 Mindful Go LLC. You may copy and use these files to install and invoke the Tomako integration. Plugin directories may reproduce and distribute these files unchanged for that purpose and display the included icon to identify the integration. All other rights are reserved. No rights to Tomako's service implementation or other uses of its trademarks are granted.
