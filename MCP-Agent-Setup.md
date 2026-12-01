# MCP agent setup for Vault Semantic MCP

Use these local configuration snippets to connect Claude Code, Cursor, and Codex to your Obsidian vault through `vault-semantic-mcp` (`theluckystrike/vault-semantic-mcp`). Every query runs locally on your machine with zero cloud uploads.

Replace `/absolute/path/to/notemods-starter-vault` with the real path to this folder on disk before saving each config file.

## What Vault Semantic MCP exposes

When you export the MCP JSON-RPC 2.0 tool manifest from `vault-semantic-mcp`, your local coding agent can call three focused tools.

- `search_vault_semantic` runs local BM25 and TF-IDF ranking across Markdown headings and `.base` files.
- `pack_graph_context` bundles top hits with backlink neighbors inside a strict token budget.
- `query_base_rows` filters typed YAML frontmatter properties across `.base` views like `CRM-Pipeline.base` and `Engineering-Sprints.base`.

## Claude Code setup

Save this block in `.mcp.json` at the root of your project or inside `~/.claude.json` under `mcpServers`.

```json
{
  "mcpServers": {
    "vault-semantic-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "vault-semantic-mcp",
        "--vault",
        "/absolute/path/to/notemods-starter-vault",
        "--budget",
        "32000"
      ],
      "env": {
        "VAULT_SEMANTIC_REDACT": "true",
        "VAULT_SEMANTIC_FORMAT": "claude-xml"
      }
    }
  }
}
```

You can also register the server from your terminal with one command.

```bash
claude mcp add vault-semantic-mcp -- npx -y vault-semantic-mcp --vault /absolute/path/to/notemods-starter-vault --budget 32000
```

## Cursor setup

Create or edit `.cursor/mcp.json` inside your workspace (or `~/.cursor/mcp.json` for global access across projects).

```json
{
  "mcpServers": {
    "vault-semantic-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "vault-semantic-mcp",
        "--vault",
        "/absolute/path/to/notemods-starter-vault",
        "--budget",
        "32000"
      ],
      "env": {
        "VAULT_SEMANTIC_REDACT": "true",
        "VAULT_SEMANTIC_FORMAT": "cursor-md"
      }
    }
  }
}
```

Reload Cursor after saving `.cursor/mcp.json`, then verify that `vault-semantic-mcp` shows a green status indicator under Settings and MCP.

## Codex setup

Add this section to `~/.codex/config.toml` so Codex CLI can read your vault notes and `.base` views on demand.

```toml
[mcp_servers.vault-semantic-mcp]
command = "npx"
args = [
  "-y",
  "vault-semantic-mcp",
  "--vault",
  "/absolute/path/to/notemods-starter-vault",
  "--budget",
  "32000"
]

[mcp_servers.vault-semantic-mcp.env]
VAULT_SEMANTIC_REDACT = "true"
VAULT_SEMANTIC_FORMAT = "codex-kv"
```

## Export directly from Obsidian

Inside Obsidian, install `theluckystrike/vault-semantic-mcp` through BRAT and run "Export MCP JSON-RPC manifest and bridge config" from the command palette. The plugin writes ready-to-use `mcp-manifest.json`, `claude_desktop_config.json`, `.cursor/mcp.json`, and `codex-config.toml` files into your `MCP-Exports` folder with your exact vault path prefilled.
