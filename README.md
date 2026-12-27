# MyPetDance MCP server

Read-only MCP server for [MyPetDance](https://mypetdance.com/), AI trend video templates for pets: upload a photo of your dog or cat, try 2 free still previews (first without sign-up), and get the viral dance or meme video back with your pet in it.

Ask your AI assistant things like "which template is the Kittens 2027 New Year Cake or Entering 2027 meme and how much does it cost?" and it can look the answer up here instead of guessing.

- Endpoint: `https://mypetdance.com/mcp` (Streamable HTTP)
- No API key, no sign-in
- Read-only: it lists templates and live prices, it can't make videos or touch accounts

It is also listed in the official MCP Registry as `com.mypetdance/templates`.

## Pricing (live via `get_pricing`)

One-time credit packs, no subscription, credits never expire, failed renders refund automatically.

**New Year Sale (through Jan 3, 2027):**

| Pack | Credits | Sale price | Regular price |
|---|---:|---:|---:|
| Try | 5 | $2.99 (-40%) | $4.99 |
| Single | 15 | $6.99 (-30%) | $9.99 |
| Party | 45 | $15.99 (-20%) | $19.99 |
| Squad | 150 | $39.99 (-20%) | $49.99 |

## Tools

| Tool | What it returns | Arguments |
|---|---|---|
| `search_templates` | Search templates by meme name, alias or keyword. Each result has the page link, how many photos to upload, lengths and credit prices. Empty query lists everything. | `query`, `limit`, `offset` |
| `get_template` | Full details of one template by slug (e.g. `entering-2027-meme-ai`), id or page URL, including its guide pages. | `slug` |
| `get_pricing` | Credit packs and live prices in US dollars. During a limited-time sale or bonus promotion, each pack also returns its `regularPrice`, `percentOff` (or `bonusCredits`), and the `promo.endsAt` date. | none |

## Connect

**Claude Code**

```bash
claude mcp add --transport http mypetdance https://mypetdance.com/mcp
```

**Claude Desktop, Cursor, Windsurf and other clients** that take a JSON config:

```json
{
  "mcpServers": {
    "mypetdance": {
      "url": "https://mypetdance.com/mcp"
    }
  }
}
```

Clients that only speak stdio can go through [mcp-remote](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "mypetdance": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mypetdance.com/mcp"]
    }
  }
}
```

## Try it with curl

```bash
curl -s https://mypetdance.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_pricing","arguments":{}}}'
```

The same data is available as plain JSON at `https://mypetdance.com/api/v1/templates`.

## About this repo

The server runs on mypetdance.com itself; this repo only holds the docs and `server.json`. Questions or problems: open an issue.

## License

MIT
