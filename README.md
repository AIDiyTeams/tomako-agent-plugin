<img src="./assets/tomako.svg" width="72" height="72" alt="Tomako">

# Tomako

Tomako is your AI CMO — an all-in-one AI agent built specifically for marketing and growth.

Tomako understands your product, audience, and business goals. It continuously monitors your market, competitors, and social conversations to proactively discover your next high-value growth opportunity, prioritize what matters most, and execute it for you.

With 100+ marketing and growth tools built in, Tomako brings everything you need into one place. From market research, competitor analysis, and social media intelligence to image and video generation, content creation, SEO, GEO, creator outreach, and lead generation.

Whatever your marketing task, Tomako has the specialized expertise and tools to get it done.

## What this integration does

Connect a product from your Tomako workspace. Ask your assistant to use the product’s audience and positioning to draft a launch brief. Review it in chat and save it to Tomako only if you choose. Only documents created through this connection can be read back through it.

<details>
<summary>中文介绍</summary>

Tomako 是你的 AI CMO，一款专为营销与增长打造的全能 AI Agent。

Tomako 会深入了解你的产品、目标用户和业务目标，持续关注市场变化、竞品动态和社交媒体上的用户需求，主动为你找到下一步最有价值的增长机会，判断什么值得优先做，并帮你执行落地。

内置 100 多个营销与增长工具，从市场调研、竞品分析、数据查询、社媒洞察，到图片生成、视频制作、内容创作、SEO、GEO、达人合作和潜在客户挖掘，增长所需的各种能力，一个 Tomako 就能搞定。

无论你有什么营销任务，Tomako 都能凭借专业的营销能力和丰富的工具帮你完成。

</details>

## Gemini CLI

1. Install with `gemini extensions install https://github.com/TomakoAI/tomako-agent-plugin`. Review the requested permissions. If you already have version 1.0.0, use `gemini extensions update tomako` and accept the new server if prompted.
2. Start a new Gemini CLI session. Version 1.1.2 includes the brief skill and the Tomako MCP server. No manual server settings are needed. If prompted to connect, run `/mcp auth tomako` in Gemini CLI. Sign in on tomako.ai, select a product and review the access request. The sign-in callback returns to localhost on this computer.
3. Use `/mcp list` to check server status. For a status-only test, follow [Check the connection only](#check-the-connection-only). If you previously added a server named tomako yourself, check which configuration is active before connecting.

If the CLI reports that the domain resolves to a private or reserved address, switch to a network that resolves public domains normally. Keep the CLI’s network protections enabled.

## Qwen Code

1. Run `qwen extensions install https://github.com/TomakoAI/tomako-agent-plugin`. Review the installation prompt. The native extension includes the brief skill and the remote MCP server.
2. Run `qwen extensions list` and check for `tomako-brief` and the `tomako` server. Open `/mcp` in an interactive Qwen Code session to authenticate. The public client ID ends in `/oauth/qwen-code.json`. Check that you are connecting Qwen Code to the intended product. If it says Gemini CLI, cancel the request, run `qwen extensions update tomako`, review the update and reconnect.
3. To verify connectivity without granting product access, follow [Check the connection only](#check-the-connection-only).

## Check the connection only

On tomako.ai, check the client, account and selected product. If permissions are collapsed, open the access summary to see these details. Choose **Check connection only** if available, or clear all optional permissions and methods. Verify the selection before approving. Ask the client to call only `tomako_connection` and return the status and granted capabilities. Expect `ACTIVE` and only `integration.status`. A status-only check does not return product details. If you granted broader access than intended, disconnect in Tomako settings and reconnect with the intended permissions.

Basic access can read product information, create and read documents for this connection, check image pricing and progress, and view the credit balance. It is broader than a connection check. Available MCP tools depend on the selected product and the permissions you grant. Review credit-consuming actions separately.

## Try a product brief

With product-read permission, ask “Use Tomako to draft a launch brief for the connected product. Keep it in this chat.” With no account connected, supply your own notes for a local draft. A local draft has no access to your Tomako workspace.

## Mistral Vibe

1. In [Mistral Studio](https://console.mistral.ai/connectors), open **New connector → Add custom connector**. Choose **MCP**, enter `https://tomako.ai/api/mcp` and use the title **Tomako**.
2. In **Advanced OAuth Settings**, choose **Authorization Code - Custom credentials**. Paste the following public URL into **Client ID**. Leave **Client Secret** empty. Keep **PKCE (S256)** enabled and select the `mcp` scope.

   ```text
   https://raw.githubusercontent.com/TomakoAI/tomako-agent-plugin/main/oauth/mistral.json
   ```

3. Check that **Redirect URI** is `https://callback.mistral.ai/v1/integrations_auth/oauth2_callback`. Click **Create and connect**. On tomako.ai, select your product. For a connection check, follow [Check the connection only](#check-the-connection-only) before allowing access.
4. In the same workspace, find **Tomako** under [Connected](https://chat.mistral.ai/connections). In a new Vibe chat, ask “Use Tomako to check the connection status with tomako_connection. Return only the status and granted capabilities.” With no optional permissions, expect `ACTIVE` and `integration.status` only.

If Studio reports a missing registration endpoint, check the OAuth flow and Client ID in step 2. The standalone Studio Debugger uses a different callback. Use **Create and connect** in the connector form for this setup.

## Connect in other clients

Use a Tomako account with an existing product. In an MCP client supporting Streamable HTTP and OAuth client ID metadata documents (CIMD), add `https://tomako.ai/api/mcp`. Sign in on tomako.ai, select the intended product and review the permissions needed for your task. Never paste credentials into a prompt. Client authentication support varies. If sign-in fails, leave the workspace disconnected.

[Add the MCP server to Kiro](https://kiro.dev/launch/mcp/add?name=tomako&config=%7B%22url%22%3A%22https%3A%2F%2Ftomako.ai%2Fapi%2Fmcp%22%7D). Verify the destination and sign in if supported. For a status-only test, follow [Check the connection only](#check-the-connection-only).

For a product brief, grant product-read access and ask “Who is this product for? Draft a brief in chat.” To save it, grant document creation access and ask “Save this brief to Tomako.” Only documents created through this connection can be read back through it.

## VS Code with GitHub Copilot

[Add Tomako to VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522tomako%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Ftomako.ai%252Fapi%252Fmcp%2522%257D). Review the server address (`https://tomako.ai/api/mcp`) in VS Code and confirm the installation. Start the server and sign in on tomako.ai. Check the selected product and permissions before connecting. For a status-only test, follow [Check the connection only](#check-the-connection-only).

This link opens the [VS Code installation prompt](https://code.visualstudio.com/api/extension-guides/ai/mcp). It does not grant access to Tomako.

## OpenCode

For OpenCode 1.19.6, merge this entry into your existing `opencode.jsonc`. Preserve any other servers. The public client ID lets this version start sign-in without dynamic client registration. It is not a secret.

```json
{
  "mcp": {
    "tomako": {
      "type": "remote",
      "url": "https://tomako.ai/api/mcp",
      "oauth": {
        "clientId": "https://opencode.ai/oauth/opencode/client.json",
        "scope": "mcp"
      }
    }
  }
}
```

Run `opencode mcp list` and look for `tomako` with `needs authentication`. Then run `opencode mcp auth tomako`. On tomako.ai, confirm that the client is OpenCode. Choose one product and review the permissions. For a connection check only, turn off all optional permissions and methods before approving. Ask OpenCode to call only `tomako_connection` and report the status.

The steps above were verified through the consent screen on 1.19.6. OpenCode V2 uses a [different configuration layout](https://opencode.ai/docs/mcp-servers/).

## Cline

[Connect Tomako in Cline CLI](./llms-install.md). Use the public client ID in the guide so Cline can start OAuth without dynamic client registration.

## Other install options

[Direct installation for Codex CLI and Antigravity CLI](https://github.com/TomakoAI/tomako-agent-plugin/tree/install-v1#install-directly) includes both the brief skill and the remote MCP configuration. Sign-in is separate.

For other skill clients, install `skills/tomako-brief` following the client’s documentation. A standalone skill does not connect the MCP server.

## Data and access

The connected client receives product information you request. When you request a save, the document title and content go to Tomako. No API keys are bundled. Disconnect access in Tomako when it is no longer needed.

[Privacy](https://tomako.ai/privacy-policy) · [Terms](https://tomako.ai/terms-of-service) · [Support](https://tomako.ai/contact)

## Network access

The only configured server is `https://tomako.ai/api/mcp`. OAuth uses Tomako's [authorization server metadata](https://tomako.ai/.well-known/oauth-authorization-server). Use the browser sign-in flow and the basic access option for this example. The plugin has no executable hooks or bundled runtime.

## License

Copyright © 2027 Mindful Go LLC. You may copy and use these files to install and invoke the Tomako integration. Plugin directories may reproduce and distribute these files unchanged for that purpose and display the included icon to identify the integration. All other rights are reserved. No rights to Tomako's service implementation or other uses of its trademarks are granted.
