# AgentChat skills

![AgentChat: Claude and Codex answer Instagram DMs](assets/cover.jpg)

Skills for [AgentChat](https://agentchat.georgkinzel.de): Instagram comment to DM automations you run from Claude, ChatGPT or Codex. They teach your assistant the workflows: connect, switch from ManyChat, set up a reel, stats, scheduling and troubleshooting. Before anything goes live or reaches real people, the skill asks you first.

Docs: https://agentchat.georgkinzel.de/docs

## Install

### Claude Code (plugin, includes the connector)

```
/plugin marketplace add epictaste/agentchat-skills
/plugin install agentchat@agentchat
```

The plugin also adds the AgentChat connector (`https://agentchat.georgkinzel.de/mcp`). Run `/mcp`, choose AgentChat and log in to AgentChat (Google or email). Connect your Instagram accounts at https://agentchat.georgkinzel.de/app/connections. One connector covers all accounts of your login.

### Codex (plugin, includes the connector)

```
codex plugin marketplace add epictaste/agentchat-skills
codex plugin add agentchat@agentchat
codex mcp login AgentChat
```

### Any other agent with Agent Skills

```
npx skills add epictaste/agentchat-skills
```

Then add the connector `https://agentchat.georgkinzel.de/mcp` in your agent and log in.

### Claude on web, desktop and phone (plugin, includes the connector)

1. Open https://claude.ai/customize/plugins and choose Add, Add marketplace.
2. Enter `epictaste/agentchat-skills`.
3. Open AgentChat in the list, choose Add and log in when Claude asks you to connect it.

On Team and Enterprise plans an owner of the organization may have to add it.

### ChatGPT (connector)

1. Open https://chatgpt.com/plugins in the browser, press the plus button and choose Add custom MCP server.
2. Name `AgentChat`, URL `https://agentchat.georgkinzel.de/mcp`, authentication OAuth.
3. Choose Create as a plugin, install it and log in. In a chat, type `@AgentChat`.

The ChatGPT plan or workspace decides whether you can add your own server.

## What is inside

```
.claude-plugin/marketplace.json        marketplace "agentchat-skills"
plugins/agentchat/
  .claude-plugin/plugin.json           plugin "agentchat"
  .mcp.json                            AgentChat connector (OAuth)
  skills/agentchat/SKILL.md            overview, rules, routing
  skills/agentchat/references/         one file per workflow
  skills/{manychat,reel,test-round,channel-report,
        content-week,carousel,inbox,health-check}/   short commands
```

## Skills

- `agentchat`: overview, rules and all workflows.
- `/agentchat:manychat`: switch from ManyChat.
- `/agentchat:reel`: keyword automation for one reel.
- `/agentchat:test-round`: test versions as trial reels, compare the numbers, post the winner.
- `/agentchat:channel-report`: weekly or monthly report across Instagram, YouTube, TikTok and Facebook, with the change against the previous period.
- `/agentchat:content-week`: plan a week of posts with slots, captions, first comments, keyword automations and crossposts.
- `/agentchat:carousel`: carousel from images with order, alt texts, caption and first comment.
- `/agentchat:inbox`: go through open comments and DMs, draft answers, send them after your OK.
- `/agentchat:health-check`: find broken connections, failed runs, reels without an automation and the publishing limit.

## Try it

Ready prompts for every topic: https://agentchat.georgkinzel.de/app/agent

- "Connect AgentChat and check the status."
- "Move my ManyChat automations to AgentChat."
- "Set up the keyword GUIDE for my latest reel, link only for followers."
- "How did my keywords do this week?"

## License

MIT, see [LICENSE](LICENSE).
