# Brila MCP server

Brila MCP Server lets an AI agent build and manage websites for local businesses with [Brila](https://brila.ai).
Give the agent a link of a business listing. The agent generates a live website, edits its sections
and images, connects a custom domain and exports the content. You sign in once with your Brila account.

The server is a hosted MCP endpoint: `https://mcp.brila.ai/mcp`. It speaks MCP Streamable HTTP. Your client
connects to it directly. There is nothing to install and no API key to copy.

### Use cases
- Generate a website for a client's business from a link of its business listing.
- Rewrite the text of a section, or swap a photo, without leaving your editor.
- Publish the site on a custom domain and check that the domain is connected.
- Export the site as Markdown, HTML or JSON.
- Summarize what the reviews of a business say.

---

## Connect

Point your client at the endpoint:

```json
{
  "mcpServers": {
    "brila": {
      "type": "http",
      "url": "https://mcp.brila.ai/mcp"
    }
  }
}
```

The server uses OAuth 2.1. The first request gets a `401` with a `WWW-Authenticate` header. A client with OAuth
support registers itself, opens a browser and asks you to sign in to Brila. Nothing else needs configuring.

If you installed the [Brila agent skills](https://github.com/Brila-AI/agent-skills) plugin, it already registers
this server as `brila`. Do not add it a second time.

### Configure your client

**Claude Code**
```bash
claude mcp add --transport http brila https://mcp.brila.ai/mcp
```
Then run `/mcp` and sign in. The status `Needs authentication` before you sign in is normal: the endpoint answered.

**Claude Desktop and claude.ai**: Settings → Connectors → **Add custom connector**, enter the URL, click **Connect**
and sign in to Brila in the browser.

**Codex**
```bash
codex mcp add brila --url https://mcp.brila.ai/mcp
codex mcp login brila
```

**Cursor**
1. Put the server in `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project). A remote server
   needs only `url`:
   ```json
   {
     "mcpServers": {
       "brila": { "url": "https://mcp.brila.ai/mcp" }
     }
   }
   ```
2. Open Cursor → Settings → MCP, click **Connect** next to `brila` and sign in in the browser.

**VS Code (agent mode)**
1. Run **MCP: Add Server** from the Command Palette, choose **HTTP** and enter the URL. Or add it by hand to
   `.vscode/mcp.json` in the project. This file uses `servers`, not `mcpServers`:
   ```json
   {
     "servers": {
       "brila": { "type": "http", "url": "https://mcp.brila.ai/mcp" }
     }
   }
   ```
2. Open the chat, switch to **Agent** mode and start the server. VS Code starts the OAuth sign-in on the first
   connection.

**Windsurf and other hosts**: paste the first JSON above into the MCP configuration of the host. Hosts name this
transport `http`, `streamable-http` or, in older clients, `SSE`. All of them mean this endpoint.

The server accepts OAuth sign-in only. A client that cannot do OAuth cannot connect to it. For a script or a
build server, use the [Brila public API](https://developers.brila.ai) with an API key instead.

### Test the connection

Send a request with no credential:

```bash
curl -i -X POST https://mcp.brila.ai/mcp
```

The answer is `401` with a `WWW-Authenticate: Bearer resource_metadata=...` header. That shows the endpoint is up
and that sign-in starts there. To call the tools by hand, use the
[MCP Inspector](https://github.com/modelcontextprotocol/inspector): choose the transport **Streamable HTTP**,
enter the URL and use **Open Auth Settings** to sign in.

---

## Tools

The server has 20 tools in three groups. Every tool carries a title and the four MCP annotation hints, so a client
can tell a read from a write and ask you before a destructive call.

### Workflows

A workflow tool does several API calls and returns one result.

| Tool | What it does |
|---|---|
| `generate_site` | Start generating a site from a **Google Maps or Yelp** business URL. It returns a `generation_id` at once. The build runs on the server and takes from about 30 seconds to a few minutes. If a generation of this business is already running, the tool resumes it. |
| `connect_domain` | Attach a custom domain to a site and check the verification a few times. If the domain is still `pending`, point your DNS at Brila and run `verify_domain` again. |
| `set_section_image` | Upload an image and set it on a section of a site in one step. |
| `analyze_reviews` | Summarize the reviews of a business: the schema.org aggregate rating and the highlights Brila took from the reviews (advantages, popular items, special touches, tips). |

### Sites and sections

| Tool | What it does |
|---|---|
| `get_generation` | Check the status of a generation by id: `queue`, `processing`, `ready` or `failed`. It answers at once. |
| `list_sites` | List your published sites. |
| `get_site` | Get a site overview: live URL, business, publish status and domain status. |
| `delete_site` | Take a site down. It takes the name, the URL and the id of the site, and deletes only if they match. |
| `export_site` | Get the content of a site as Markdown, HTML or JSON. |
| `list_sections` | List the parts of a site that you can edit. |
| `get_section` | Read one editable part of a site. |
| `update_section` | Edit the content of a section. Read the section with `get_section` first, change the fields and send them back. |

### Domains, images and account

| Tool | What it does |
|---|---|
| `add_domain` | Attach a custom domain to a site. |
| `verify_domain` | Check whether the custom domain of a site is connected yet. |
| `remove_domain` | Remove the custom domain of a site. |
| `list_uploads` | List the images you uploaded. |
| `upload_image` | Upload a photo (base64-encoded JPEG, PNG or WebP) for use on a site. |
| `delete_upload` | Delete an uploaded image by id. |
| `account_info` | Show your Brila plan and the site-creation budget that is left. On the free plan it also lists the plans you can buy. |
| `create_subscription_checkout` | Start a subscription purchase. It returns a payment link that you open in a browser. |

`delete_site`, `remove_domain` and `delete_upload` are marked destructive. All other writes are not.

In Claude Code (2.1.199 or later), every `delete_site` call also asks you for approval. A `claude -p` run has no
dialog, so it refuses the call. For a script, delete a site through the [Brila public API](https://developers.brila.ai).
This approval is specific to Claude Code: do not rely on it in other clients.

---

## Generation, plans and limits

- **Generating a site needs an active Brila subscription.** Call `account_info` to see your plan. On the free
  plan, ask the agent to run `create_subscription_checkout`: it returns a payment link, and the plan activates
  after you pay. See [the plans](https://brila.ai/pricing).
- **Generation is asynchronous.** `generate_site` returns a `generation_id`. The agent then calls `get_generation`
  until the status is `ready`, and calls `get_site` or `export_site` for the live URL and the content.
- **Status checks are rate-limited.** One generation accepts about one check every 45 seconds. A check that comes
  too soon returns `429 Too Many Requests` and the number of seconds to wait. The agent waits that long and checks once.
- **Images** must be JPEG, PNG or WebP. Brila does not accept SVG uploads.

---

## For agents and automation

- [`/.well-known/mcp/server-card.json`](https://mcp.brila.ai/.well-known/mcp/server-card.json) is the MCP server
  card. It describes the server, the transport, the sign-in and every tool. It needs no sign-in.
- [`/.well-known/oauth-protected-resource`](https://mcp.brila.ai/.well-known/oauth-protected-resource) is the OAuth
  Protected Resource Metadata (RFC 9728). It names the authorization server.
- [`/.well-known/oauth-authorization-server`](https://api.brila.ai/.well-known/oauth-authorization-server) on
  `api.brila.ai` is the authorization server metadata (RFC 8414). Sign-in uses the authorization code flow with
  PKCE (`S256`). A client registers itself through Dynamic Client Registration (RFC 7591) at `api.brila.ai`.
- [`/.well-known/agent-skills/index.json`](https://api.brila.ai/.well-known/agent-skills/index.json) lists the Brila
  agent skills. They live in [Brila-AI/agent-skills](https://github.com/Brila-AI/agent-skills).
- The [Brila public API](https://developers.brila.ai) is the REST API behind these tools.

---

## FAQ

**My client says the server needs authentication. Is something broken?**
No. That is the normal state before you sign in. The endpoint answered and waits for you.

**Do I need an API key?**
No. The server accepts the OAuth sign-in only. Your Brila account carries the plan.

**`generate_site` refuses my link. What now?**
The tool accepts a Google Maps link (`maps.app.goo.gl/...`) or a Yelp page (`yelp.com/biz/...`). In Google Maps,
use **Share → Copy link**. The error text says the same, so the agent can relay it.

**Do I need Node.js or `npx mcp-remote`?**
No. The server speaks Streamable HTTP, so your client connects to it directly.

**Where is my data processed?**
The server runs at `mcp.brila.ai`. The Brila [terms](https://brila.ai/terms-and-conditions) and
[privacy policy](https://brila.ai/privacy-policy) apply.

**Need help?**
Join [Discord](https://discord.gg/uQ97scyNTX).

---

## License

The files in this repository are licensed under [Apache-2.0](LICENSE). The license covers these files only. The
Brila MCP server itself and the content it returns are not part of this license. They stay under the Brila
[terms](https://brila.ai/terms-and-conditions) and [privacy policy](https://brila.ai/privacy-policy).

---

## Credits

© Brila. Terms, privacy and support links are on [brila.ai](https://brila.ai).
