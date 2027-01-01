# Tomako

Tomako is an AI CMO for software founders and small teams. It finds growth opportunities in SEO, GEO, social and creator outreach, then does the work.

## Install directly

These are direct installs from Tomako. Installation alone does not sign you in or grant access to your products. Check the files before installing. Client support for sign-in can vary.

### Codex CLI

```sh
codex plugin marketplace add AIDiyTeams/tomako-agent-plugin@install-v1
codex plugin add tomako@tomako-direct
```

Open the Tomako plugin in Codex and check that the skill and MCP server are listed. If the client requests sign-in, check the domain before continuing. To remove the plugin, run `codex plugin remove tomako@tomako-direct`.

### Antigravity CLI

```sh
git clone --single-branch --branch install-v1 https://github.com/AIDiyTeams/tomako-agent-plugin.git tomako-install
agy plugin validate --strict ./tomako-install/antigravity
agy plugin install ./tomako-install/antigravity
```

Open `/plugin`, expand Tomako under Installed and choose Sign in. To remove the plugin, run `agy plugin uninstall tomako`.

## Try a product brief

Ask “Use Tomako to draft a launch brief for the connected product. Keep it in this chat.” With no account connected, supply your own notes for a local draft. A local draft has no access to your Tomako workspace.

## Connect an account

Use a Tomako account with an existing product. In an MCP client supporting Streamable HTTP and OAuth client ID metadata documents (CIMD), add `https://tomako.ai/api/mcp`. Sign in on tomako.ai, select the intended product and choose basic access. Never paste credentials into a prompt. Client authentication support varies. If sign-in fails, leave the workspace disconnected.

Ask “Which Tomako product is connected, and who is it for?” Compare the result with your product profile. To save a draft, ask “Save this brief to Tomako.” Check the document in Tomako. Only documents created through this connection can be read back through it.

## Data and access

The connected client receives product information you request. When you request a save, the document title and content go to Tomako. No API keys are bundled. Disconnect access in Tomako when it is no longer needed.

[Privacy](https://tomako.ai/privacy-policy) · [Terms](https://tomako.ai/terms-of-service) · [Support](https://tomako.ai/contact)

## Network access

The only configured server is `https://tomako.ai/api/mcp`. OAuth uses Tomako's [authorization server metadata](https://tomako.ai/.well-known/oauth-authorization-server). Use the browser sign-in flow and the basic access option for this example. The plugin has no executable hooks or bundled runtime.

## License

Copyright © 2027 Mindful Go LLC. You may copy and use these files to install and invoke the Tomako integration. Plugin directories may reproduce and distribute these files unchanged for that purpose and display the included icon to identify the integration. All other rights are reserved. No rights to Tomako's service implementation or other uses of its trademarks are granted.
