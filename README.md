<p align="center">
  <img src="https://create.agenticfruit.com/icon.png" alt="AgenticFruit logo" width="96">
</p>

<h1 align="center">AgenticFruit: TikTok Trends Plugin for Claude</h1>

<p align="center">
  See what's rising on TikTok without leaving Claude.<br>
  Daily US hashtag trends for 15 industries. Read-only. Works over MCP.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#what-you-can-ask">What you can ask</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="https://create.agenticfruit.com/guides/connect-to-claude">Connect guide</a>
</p>

---

AgenticFruit is a Claude plugin and MCP server that brings TikTok hashtag trends into a chat. It uses United States hashtag rankings from TikTok Creative Center, collected daily, over 7, 30 and 90 days. It is useful for marketers, creators and content teams deciding what to post next.

## Install

### Claude Code

```
/plugin marketplace add agentic-fruit/agenticfruit-mcp-content-automation
/plugin install agenticfruit@agenticfruit
```

Then run `/mcp`, pick `agenticfruit` and sign in.

### Claude on the web or desktop

Add a custom connector with this address, or follow the [connect guide](https://create.agenticfruit.com/guides/connect-to-claude):

```
https://create.agenticfruit.com/mcp
```

You need a free [AgenticFruit](https://create.agenticfruit.com) account with a confirmed email.

## What you can ask

- "What TikTok hashtags are rising in beauty this week?"
- "Search TikTok trends for meal prep over the last 30 days."
- "Show me the history of #skincare."
- "Which trends fit my brand, and what video could I make?" (needs a saved brand profile)

## Tools

| Tool | What it returns |
|---|---|
| `get_rising` | Hashtags rising now, strongest first (30 or 90 day data) |
| `search_trends` | Hashtags matching a name, topic or industry |
| `get_hashtag` | One hashtag with its popularity history |
| `list_niches` | The 15 industries |
| `list_runs` | When the data was last collected |
| `get_brand_matches` | Hashtags related to your brand, each with a video idea |
| `get_brand_profile` | Your saved brand profile |

## Industries covered

Apparel & Accessories · Baby, Kids & Maternity · Beauty & Personal Care · Education · Food & Beverage · Games · Health · Home Improvement · Household Products · News & Entertainment · Pets · Sports & Outdoor · Tech & Electronics · Travel · Vehicle & Transportation

## FAQ

**Can Claude see TikTok trends?**
Yes, once you add the AgenticFruit plugin or connector.

**What does "rising" mean?**
A hashtag is rising when its last three days beat the same days a week earlier, it went up on most of the last week, and it is already near its own peak.

**Which country is the data for?**
The United States.

**Is it free?**
It needs a free AgenticFruit account. No paid plan is required.

**Can it post to TikTok or change anything?**
No. Every tool is read-only.

## Privacy and support

[Privacy policy](https://create.agenticfruit.com/privacy) · [support@agenticfruit.com](mailto:support@agenticfruit.com)

AgenticFruit is not affiliated with TikTok or Anthropic.
