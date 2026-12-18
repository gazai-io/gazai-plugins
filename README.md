# GAZAI plugin for AI apps

Connect your AI app to [GAZAI](https://gazai.ai) and work on GAZAI from a conversation: write Creator Studio characters and stories for Anini, order art and music with your tokens, send a work to your Anini account to play, read how your published works perform, and run GAZAI AI tools or build your own.

Installing the plugin adds three things in one step:

- **The GAZAI connector.** Your AI app talks to GAZAI under your account, limited to the permissions you choose.
- **The Creator Studio skill.** It tells the AI app the order to work in and what to ask you first.
- **The AI tools skill.** It tells the AI app to read a tool's inputs and price before running it, and to ask you before it spends tokens or publishes a tool.

> **Not open yet.** Sign-in starts working when GAZAI switches the connector on for `gazai.ai`. Until then you can install the plugin, but connecting will fail.

## Install

### Claude desktop app

1. Open **Customize**, then **Plugins**.
2. Select **Add**, then **Add marketplace**, and enter `gazai-io/gazai-plugins`.
3. Open the GAZAI plugin and select **Add**.
4. Open the plugin's **Connectors** tab and connect GAZAI. The GAZAI sign-in page opens.

### Claude Code

```
/plugin marketplace add gazai-io/gazai-plugins
/plugin install gazai@gazai
```

Then run `/mcp` and sign in to GAZAI.

### Codex

```
codex plugin marketplace add gazai-io/gazai-plugins
codex plugin add gazai@gazai
```

Start a new session after installing, then sign in when Codex asks.

### Other AI apps

ChatGPT, Grok Build, Muse and any app that supports remote MCP servers can connect without this plugin. Sign in to GAZAI and open **AI connections** in the account menu for the steps.

## What you control

- **Permissions.** On the GAZAI sign-in page you tick what the app may do: view models, generate, browse, run or manage AI tools, read or edit Creator Studio drafts, send works to Anini privately, record your declarations and publish after asking you, upload pictures and videos, view performance, view earnings. Creating and editing AI tools also needs a GAZAI account that is allowed to manage AI tools.
- **Spending.** You set a daily token limit for each app. The app tells you the token cost before it generates.
- **Going public.** The age rating, the rights confirmation and going public are yours to decide. Unless you allow more, the app hands you a link and you do these in the GAZAI editor. If you tick the separate permission to record your declarations and publish, the app asks you in the chat each time and acts on your answer. GAZAI cannot check that the app asked, so tick it only for an app you trust. A remix always goes public in the editor.
- **Publishing AI tools.** An AI tool the app creates or copies starts private. The app confirms its name, price and audience with you, and publishes it only after you say so. GAZAI cannot check that the app asked, so tick the permission to manage AI tools only for an app you trust.
- **Disconnecting.** **AI connections** on GAZAI lists every connected app, and you can disconnect any of them.

The plugin holds no key and no password.

## Privacy

The connector sends requests to GAZAI under your account. See the [GAZAI privacy policy](https://gazai.ai/privacy-policy) and [terms of service](https://gazai.ai/terms-of-service).

## License

[MIT](LICENSE)
