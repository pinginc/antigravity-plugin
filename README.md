# Laurel plugin for Antigravity

Your own [Laurel](https://www.laurel.ai) time in [Google Antigravity](https://antigravity.google): the time entries you recorded and the work activity Laurel captured for you.

Read-only. The plugin never creates or changes time entries.

## What's inside

```
plugin.json       # Antigravity manifest
mcp_config.json   # the Laurel MCP server: https://api.laurel.ai/mcp
assets/logo.png
```

The MCP server exposes two tools, both scoped to the signed-in user:

| Tool | Returns |
| --- | --- |
| `get_my_time_entries` | Your recorded entries: work date, narrative, duration, matter/engagement, work codes |
| `get_my_activities` | Work Laurel captured for you: documents, email, meetings, calls, with start/stop times |

In Antigravity the server is namespaced as `laurel_laurel`.

## Sign-in

Sign-in uses your normal Laurel login through OAuth (PKCE, public client). Laurel does not support dynamic client registration, so `mcp_config.json` carries a pre-registered Auth0 client ID.

> **TODO:** the Antigravity client ID is `TBD`. Create dedicated dev and prod Auth0 clients with these allowed callback URLs, then set `oauth.clientId`:
>
> - `https://antigravity.google/oauth-callback`
> - `https://antigravity.google.com/oauth/callback`

## Install

```sh
agy plugin validate --strict .
agy plugin install .
# or, from GitHub:
agy plugin install https://github.com/pinginc/antigravity-plugin
```

In a chat, `/plugin install <path>` does the same.

## Testing against dev

Point `mcp_config.json` at `https://ask.iad.dev.timeautomation.com/mcp` and the dev client ID, reinstall, and do not commit the change.
