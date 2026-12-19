# [![Context.dev OpenClaw Plugin](https://raw.githubusercontent.com/context-dot-dev/openclaw-context/main/docs/assets/context-dev-openclaw.png)](https://www.context.dev/)

Use Context.dev for native OpenClaw search and page reads. Connect the hosted
MCP server separately for structured extraction and site research.

## Native plugin

```bash
openclaw plugins install clawhub:@contextdev/openclaw-context
openclaw gateway restart
```

Set `CONTEXT_API_KEY` to use Context.dev as OpenClaw's native `web_search` and
`web_fetch` provider or call the dedicated `context_search` and
`context_scrape` tools.

## Optional MCP connection

For 12 tools that can inspect jobs and request history, add the read-only full profile and sign in with OAuth.
You can use this connection independently of the native provider.

```bash
openclaw mcp add context \
  --url "https://mcp.context.dev/mcp?profile=full&read_only=true&auth=required" \
  --transport streamable-http \
  --auth oauth \
  --parallel \
  --connect-timeout 30 \
  --timeout 180 \
  --no-probe
openclaw mcp login context
```

Run `openclaw mcp probe context` to inspect the tools after sign-in.

| Tools | Use them for |
| --- | --- |
| `search` and `scrape` | Find sources, read pages, take screenshots and extract JSON |
| `enrich` and `usage` | Match a professional profile or check account credits |
| `map` and `crawl` | Discover URLs and follow links within a site |
| `answer` and `brand` | Research a question or retrieve brand assets for a domain |
| `batch` and `monitor` | Inspect asynchronous jobs, recurring checks and history |
| `logs` and `webhooks` | Inspect request metadata or delivery attempts |

The setup above blocks changes even with a broad credential. To allow changes,
use `https://mcp.context.dev/mcp?profile=full&auth=required` in the command instead
and grant both `api.read` and `api.write`. Keep per-call approval on for
`manage_batch`, `manage_monitor`, `feedback`, `retry_webhook` and `interact`.
Review each target, cost and schedule. Sanitize feedback before confirming.

For a smaller setup, use `https://mcp.context.dev/mcp`. Direct connections can
search and read pages before sign-in. Signing in adds `map`, `answer`, `enrich`, `usage`,
extra search indexes and more page formats. Check `usage` for free to verify OAuth.

If you see `MCP_UPGRADE_REQUIRED`, refresh the tool list or reconnect, check
[saved filters](https://docs.context.dev/install-mcp#upgrade-an-existing-connection)
and start a new session. The native `context_search` and `context_scrape` names
stay the same.

The [companion skill](skills/context-dev/SKILL.md) is installed separately
with `openclaw skills install @contextdev/context-dev`. See the [job examples](https://docs.context.dev/install-mcp#batches-and-monitors) for actions and recovery.

See <https://docs.context.dev> for Context.dev API documentation and
<https://www.context.dev/term> for terms of use.
