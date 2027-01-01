# Tomako

Tomako is your AI CMO — an all-in-one AI agent built specifically for marketing and growth.

Tomako understands your product, audience, and business goals. It continuously monitors your market, competitors, and social conversations to proactively discover your next high-value growth opportunity, prioritize what matters most, and execute it for you.

With 100+ marketing and growth tools built in, Tomako brings everything you need into one place. From market research, competitor analysis, and social media intelligence to image and video generation, content creation, SEO, GEO, creator outreach, and lead generation.

Whatever your marketing task, Tomako has the specialized expertise and tools to get it done.

## What this integration does

Connect a product from your Tomako workspace. Ask your assistant to use the product’s audience and positioning to draft a launch brief. Review it in chat and save it to Tomako only if you choose. Only documents created through this connection can be read back through it.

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
