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

### Any agent with Agent Skills, including Codex

```
npx skills add epictaste/agentchat-skills
```

Then connect AgentChat in your agent, for Codex:

```
codex mcp add agentchat --url https://agentchat.georgkinzel.de/mcp
codex mcp login agentchat
```

### Claude.ai

1. Download this repository (Code, Download ZIP) and unpack it.
2. Zip the folder `plugins/agentchat/skills/agentchat` on its own.
3. Upload that ZIP under Settings, Capabilities, Skills.
4. Add the connector under Settings, Connectors, Add custom connector: name `AgentChat`, URL `https://agentchat.georgkinzel.de/mcp`.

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

- "Connect AgentChat and check the status."
- "Move my ManyChat automations to AgentChat."
- "Set up the keyword GUIDE for my latest reel, link only for followers."
- "How did my keywords do this week?"

## License

MIT, see [LICENSE](LICENSE).
