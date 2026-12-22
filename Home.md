# Google Ads Agent — Gemini CLI Extension

Live Google Ads API access from your terminal via [Gemini CLI](https://github.com/google-gemini/gemini-cli). Ask about campaigns, find wasted spend, audit accounts, and get optimization recommendations through natural conversation.

## Quick Start

```bash
gemini extensions install https://github.com/itallstartedwithaidea/google-ads-gemini-extension
gemini
/google-ads:login      # browser opens — pick your Google account, approve
list my Google Ads accounts
```

That's it — zero Cloud Console setup, no client IDs, nothing to paste. Your session ID is stored in your OS keychain. Remote tools fetch that session's Google tokens from ahmeego.com while they run and hold them in memory; the tokens are not saved on your computer. Prefer to keep everything local? Use your own API credentials (Method 1 in the README) and leave `GADS_SITE_URL` unset.

## Slash Commands

| Command | What It Does |
|---------|-------------|
| `/google-ads:login` | Hosted OAuth sign-in (recommended) |
| `/google-ads:switch <email>` | Switch between signed-in identities |
| `/google-ads:status` | Show current session and account access |
| `/google-ads:logout` | Sign out |

## The Two Commands That Solve Most Problems

The MCP server reads config **once at process startup**. If something stops working:

```text
/quit          # then restart gemini (NOT just /clear)
/google-ads:logout && /google-ads:login
```

This fixes ~80% of "0 accounts available" / "session expired" reports.

## Docs

- [README — full click-by-click setup](https://github.com/itallstartedwithaidea/google-ads-gemini-extension#readme)
- [CHANGELOG](https://github.com/itallstartedwithaidea/google-ads-gemini-extension/blob/main/CHANGELOG.md)
- [Releases](https://github.com/itallstartedwithaidea/google-ads-gemini-extension/releases)

## Related

- [gemini-cli-googleadsagent](https://github.com/itallstartedwithaidea/gemini-cli-googleadsagent) — Gemini CLI commands & agent skills
- [google-ads-mcp](https://github.com/itallstartedwithaidea/google-ads-mcp) — Python MCP server (29 tools)
- [ahmeego.com](https://www.ahmeego.com) — the backend powering remote account access

## Use Buddy without any setup

**[Buddy by Ahmeego](https://ahmeego.com)** is our hosted Google Ads agent. No API keys needed.

- **Inside Claude, Cursor or Gemini CLI:** add the connector `https://mcp.ahmeego.com/mcp` and sign in with Google ([setup guide](https://ahmeego.com/docs/mcp/))
- **On the web:** [ahmeego.com](https://ahmeego.com)
- **On your phone:** [iPhone and Android](https://ahmeego.com/apps/)

Buddy reads Google Ads, Analytics and Search Console, and shows you every change before it is made.
