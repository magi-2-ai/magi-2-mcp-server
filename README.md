# MAGI-2 AI Studio MCP Server

A zero-auth remote Streamable HTTP MCP server for MAGI-2 AI Web Studio — no API key, no local install.

**Endpoint:** `https://magi-2-ai.com/mcp`

## Tools

- `build_magi2_six_field_prompt` — builds a canonical six-field MAGI-2 prompt (Subject, Scene, Action, Light, Camera, Audio) for 4-30 second clips.
- `estimate_magi2_clip_cost` — estimates the credit and pack cost of a clip (14 credits/second).
- `plan_magi2_20_ref_budget` — plans up to 20 multimodal reference slots (up to 10 images, 5 videos, 5 audio).
- `compare_magi2_models` — compares MAGI-2 with other video models on quality and API cost.

## Quick start

Add the server `magi-2-ai-studio` to your MCP client, using the Streamable HTTP endpoint `https://magi-2-ai.com/mcp`. There is no API key and nothing to install locally. Each snippet below is labelled with the client it is for.

### Claude Desktop

Add this entry to `claude_desktop_config.json` (see `claude_desktop_config.json` in this repository), then restart Claude Desktop:

```json
{
  "mcpServers": {
    "magi-2-ai-studio": {
      "type": "http",
      "url": "https://magi-2-ai.com/mcp"
    }
  }
}
```

Note: Claude's current Help Centre also offers adding a remote server in the app as a custom connector (Settings > Connectors > Add custom connector), using just the server URL above and no API key.

### Cursor

Add this entry to `.cursor/mcp.json` (see `.cursor/mcp.json` in this repository). Cursor's documented remote-server format uses `url` only, with no `type` field:

```json
{
  "mcpServers": {
    "magi-2-ai-studio": {
      "url": "https://magi-2-ai.com/mcp"
    }
  }
}
```

### Windsurf

Add this entry to `windsurf/mcp_config.json` (see `windsurf/mcp_config.json` in this repository). Windsurf's documentation states that remote HTTP MCP servers accept a `serverUrl` or `url` field; this repository uses `url`:

```json
{
  "mcpServers": {
    "magi-2-ai-studio": {
      "url": "https://magi-2-ai.com/mcp"
    }
  }
}
```

## Files in this repository

- `claude_desktop_config.json` — Claude Desktop configuration for this server.
- `.cursor/mcp.json` — Cursor configuration for this server.
- `windsurf/mcp_config.json` — Windsurf configuration for this server.

## Links

- MAGI-2 AI Web Studio: https://magi-2-ai.com
- Main repository: https://github.com/magi-2-ai/magi-2-ai

---

magi-2-ai.com is an independent third-party web workspace and community resource for Sand.ai MAGI-2 and is not officially affiliated with Sand.ai.
