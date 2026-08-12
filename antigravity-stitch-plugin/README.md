# Stitch ↔ Antigravity — One-Click Setup

Connect **Google Stitch** to **Antigravity CLI / IDE** so you can design UI screens just by chatting.

Ask the Antigravity agent to "design a login page in dark mode with a sidebar" and watch it generate a real Stitch screen — HTML, screenshot, editable, all inside your environment.

---

## What you get

- **`stitch` MCP server** — exposes Stitch's tools (`generate_screen_from_text`, `edit_screens`, `get_screen`, variants, export) directly to Antigravity.
- **`stitch-mcp` agent skill** — tells Antigravity how and when to use the tools, with design-system-aware workflow.

---

## Prerequisites

You need these installed already:

1. **Node.js 20+** — check with `node --version`. If missing, get it from [nodejs.org](https://nodejs.org/).
2. **Antigravity CLI / IDE**.
3. **A Stitch API key** — grab one from [stitch.withgoogle.com](https://stitch.withgoogle.com/) (sign in with Google → account settings).

---

## Install — 4 steps

### 1. Download this folder

If you haven't already:
```bash
git clone https://github.com/devinilabs/claude-stitch-setup.git antigravity-stitch-plugin
cd antigravity-stitch-plugin
```

### 2. Add your API key

```bash
cp .env.example .env
```

Then open `.env` in any text editor and replace `your-stitch-api-key-here` with your real key.

### 3. Setup Dependencies

Run `npm install` inside this folder to install the MCP server dependencies.

### 4. Install into Antigravity

Add the plugin to Antigravity by running:
```bash
agy plugin install .
```

To enable the MCP tools, add the following entry to your global Antigravity `mcp_servers.json` configuration file:

```json
{
  "mcpServers": {
    "stitch": {
      "command": "node",
      "args": ["<absolute-path-to-this-folder>/bin/stitch-mcp-server.mjs"],
      "env": {
        "STITCH_API_KEY": "your-api-key-here"
      }
    }
  }
}
```
*(Replace `<absolute-path-to-this-folder>` with the actual path, e.g. `C:/Users/Olaoluwa/Desktop/antigravitystitch/antigravity-stitch-plugin`)*

---

## Verify it works

In the Antigravity IDE or CLI, type:

> Design a modern pricing page with 3 tiers, dark mode, purple accents.

Antigravity will call Stitch and return a screenshot + HTML link.
