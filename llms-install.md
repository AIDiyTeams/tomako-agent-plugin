# Connect Tomako in Cline

These instructions target Cline CLI 3.0.77. They configure the remote Tomako MCP server. No local server, API key, or client secret is required.

1. Locate the MCP settings for your active Cline configuration. With the default CLI configuration the file is `~/.cline/data/settings/cline_mcp_settings.json`. If an entry for `tomako` already exists, check it before changing anything. Preserve other servers and do not enable automatic tool approval.
2. Merge the following entry into `mcpServers`. Keep `oauthClient` beside `transport`. Adding only the URL can cause a dynamic registration error.

```json
{
  "mcpServers": {
    "tomako": {
      "transport": {
        "type": "streamableHttp",
        "url": "https://tomako.ai/api/mcp"
      },
      "oauthClient": {
        "clientId": "https://raw.githubusercontent.com/TomakoAI/tomako-agent-plugin/main/oauth/cline.json"
      }
    }
  }
}
```

3. Run `cline mcp`. Select **tomako** and choose **Authorize OAuth**. Sign in on tomako.ai. Check the client and the selected product before approving. The browser returns to a local callback on the computer running Cline.
4. For a connection check only, open the access summary if needed. Choose **Check connection only** if available, or turn off every optional permission and method. Ask Cline to call only `tomako_connection` and report the status and granted permissions. Do not share tokens or workspace files.

Installation and the OAuth redirect to the consent screen were checked using Cline CLI 3.0.77 and Cline Core 0.2.3. Authenticated tool execution in Cline has not been verified. To disconnect, revoke access in Tomako and remove only the Tomako entry from Cline.
