# Hackobar

[Hackobar](https://hackobar.com) brings AI news, research and software releases into ChatGPT. Read a short brief or combine up to three sources in a digest that groups duplicate coverage.

**Connection support** is currently limited to ChatGPT. Other MCP clients can discover the tools, but their sign-in callbacks are not enabled. This repository contains the [published server manifest](server.json) and instructions for the hosted service. There is no local install.

## Connect in ChatGPT

1. Check your [Hackobar Pro access](https://hackobar.com/pro). New subscribers get a seven-day trial with a payment method, then pay US$5 per month until canceled. Returning subscribers pay US$5 at checkout. All five tools require an active trial or membership.
2. Open [Hackobar in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6adae0cc3b00819193fa951a01e2a55d) and select **Connect**. If prompted, select **Update access**.
3. Sign in with the same email you used on Hackobar and approve read-only access. Open a new chat and try one of the prompts below.

## Try a prompt

| Ask Hackobar | What to expect |
|---|---|
| What are today's top three AI stories? Include links to the original coverage. | Up to three ranked stories with source links. |
| What AI research appeared on arXiv this week? Show two papers with links. | Recent papers from the selected source, when available. |
| Combine GitHub, Hacker News and Hugging Face into a weekly digest for builders. | A digest that removes duplicate links across the selected sources. |
| Which sources have updated recently? | Source refresh schedules and the latest available ingestion times. |

## Hosted MCP server

The [official MCP Registry record](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.janag0uda%2Fhackobar/versions/latest) lists `io.github.janag0uda/hackobar`. The server uses Streamable HTTP with OAuth and the `digest.read` scope.

```text
https://hackobar-chatgpt-plugin.satya-3bf.workers.dev/v2/mcp
```

| Read-only tool | Result |
|---|---|
| `get_ai_brief` | The daily or weekly summary. For individual story links, use the news feed. |
| `get_ai_news` | Ranked or recent stories filtered by audience, time window and source. |
| `get_story` | Details and related coverage for a story from the feed. |
| `list_news_sources` | Source coverage, refresh schedules and ingestion times. |
| `get_custom_digest` | A digest for one audience across two or three sources. |

Coverage varies as sources refresh. Summaries use AI and may contain errors. Check the original reporting. The tools cannot modify your account, retrieve your saved watchlist or manage billing.

## Help and access

If sign-in fails, confirm your membership and reconnect in ChatGPT with the same email. [Manage your membership](https://hackobar.com/member/account) on Hackobar. Disconnecting the plugin does not cancel a subscription.

[Support](https://hackobar.com/support) · [Privacy](https://hackobar.com/privacy) · [Terms](https://hackobar.com/terms)
