# Connect AgentChat

Goal: the AgentChat tools are available in this assistant and `status` shows a connected Instagram account.

## 1. Accounts

For comment to DM automations the user needs an Instagram creator or business account or a Facebook page. For posting, YouTube and TikTok work too.

1. They log in at https://agentchat.georgkinzel.de/start with Google or email and password (or during the connector login below).
2. Then they press "Add account" at https://agentchat.georgkinzel.de/app/connections and pick a platform (Instagram, Facebook, YouTube, TikTok). They can connect as many accounts as they like. Everything belongs to the login, so every account of the login can post to the connected channels. If a login expires, they press "Reconnect" in that row.

The 7 day trial starts when the first account is connected.

## 2. Way 1: connector with login (recommended)

Connector URL: `https://agentchat.georgkinzel.de/mcp`. No key to copy. One connector per login covers all its Instagram accounts. The assistant opens a login page, the user logs in to AgentChat and clicks Allow. The same steps with copy buttons, plus ready prompts for every topic: https://agentchat.georgkinzel.de/app/agent

- Claude on web, desktop and phone: the plugin brings skills and connector. Customize, Plugins, Add, Add marketplace, enter `epictaste/agentchat-skills`, then add AgentChat and log in. Only the connector: Customize, Connectors, Add, Add custom connector, name `AgentChat`, URL as above. On Team and Enterprise plans an owner may have to add it.
- Claude Code: `claude mcp add --transport http agentchat https://agentchat.georgkinzel.de/mcp`, then `/mcp` and choose AgentChat to log in. If the AgentChat plugin is installed, the connector is already there, only the login is missing. If you just installed the plugin from the command line, the running session does not see it yet: tell the user to type `/reload-plugins`, then `/mcp`, scroll down to the plugin section, choose `plugin:agentchat:AgentChat`, Authenticate and log in to AgentChat. Then they say "done" and you continue.
- ChatGPT: open https://chatgpt.com/plugins in the browser, plus button, Add custom MCP server. Name `AgentChat`, URL as above, authentication OAuth, then Create as a plugin, install it and type `@AgentChat` in a chat. The plan or workspace decides whether the user can add their own server.
- Codex: `codex plugin marketplace add epictaste/agentchat-skills`, `codex plugin add agentchat@agentchat`, then `codex mcp login AgentChat`. Only the connector: `codex mcp add agentchat --url https://agentchat.georgkinzel.de/mcp`, then `codex mcp login agentchat`.

## 3. Way 2: API key

For n8n, Make, scripts, the REST API and MCP clients that can send a header but do not support OAuth.

1. There is one key per login, and it covers all Instagram accounts of that login. The user generates it at https://agentchat.georgkinzel.de/app/settings/assistant, section API key, with "Generate new key". It is shown only once. Connecting an account does not show a key. Lost it? Generate a new one; the old one stops working at once.
2. Always send it as header `Authorization: Bearer <key>`, never in a URL.
3. MCP: URL `https://agentchat.georgkinzel.de/mcp` plus that header. Claude Code: `claude mcp add --transport http agentchat https://agentchat.georgkinzel.de/mcp --header "Authorization: Bearer <key>"`. Pick the account with the parameter `account`, as with the connector.
4. REST: base `https://agentchat.georgkinzel.de/api/v1`, reference `https://agentchat.georgkinzel.de/api/v1/openapi.json`. Pick the account with the query parameter `?account=@username` (or id). Without it the default account is used.

Never ask the user to paste the key into the chat if a connector login is possible.

## 4. Check

Call `status`. Good signs: `account` shows the username, `accounts` lists every connected Instagram account, `account_status` is `active`, `webhook_subscriptions` lists comments and messages. If webhooks are missing, call `subscribe_webhooks` once. Then continue with the workflow the user wanted.

Several accounts: every tool takes the optional parameter `account` (`@username` or id). Without it the default account is used (`status` marks it with `default`, the user sets it in the dashboard). `account` applies to that one call only and never changes the default, so when working on any account other than the default, pass `account` on every call. If the user has more than one account and does not say which, ask before writing anything.

`status` says no Instagram account is connected: send the user to https://agentchat.georgkinzel.de/app/connections.
