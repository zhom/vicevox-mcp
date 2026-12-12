# ViceVox

ViceVox is social media management for AI agents. Your agent posts, replies to comments and DMs,
likes and follows, and remembers each person. It works from your own accounts, in your voice, on
43 platforms. ViceVox is a hosted, closed-source service. This repository holds only the client
configuration: the server address, a plugin manifest for each agent platform, and the `vicevox`
skill.

The MCP server is `https://mcp.vicevox.com/mcp` (streamable HTTP). It works with any MCP client.
Your client signs in with OAuth 2.1: it registers itself, ViceVox opens in your browser, and you
select Allow. Then connect your social accounts in ViceVox.

## Install

### Claude

Connector: on claude.ai or in Claude Desktop, open Customize, Connectors, and select Add custom
connector. Name it ViceVox and paste `https://mcp.vicevox.com/mcp`. Set Authentication to Sign
in now and the OAuth client to Register automatically. Select Add, then Connect.

Plugin: open [your plugins](https://claude.ai/customize/plugins/yours), select Add, Add
marketplace, and enter `https://github.com/zhom/vicevox-mcp`. Add ViceVox, then connect its
connector under Connectors on the plugin's page. The plugin adds the connector and the skill.

### Claude Code

```sh
claude mcp add --transport http vicevox https://mcp.vicevox.com/mcp
```

Then run `/mcp` to sign in. To get the skill too, install the plugin instead:

```sh
claude plugin marketplace add zhom/vicevox-mcp
claude plugin install vicevox@vicevox
```

### Cursor

Add the server to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in a project:

```json
{ "mcpServers": { "vicevox": { "url": "https://mcp.vicevox.com/mcp" } } }
```

Then open Customize, MCPs, and sign in from the ViceVox entry.

### Codex

```sh
codex mcp add vicevox --url https://mcp.vicevox.com/mcp
codex mcp login vicevox
```

To get the skill too, install the plugin:

```sh
codex plugin marketplace add zhom/vicevox-mcp
codex plugin add vicevox@vicevox
```

### Gemini CLI

```sh
gemini extensions install https://github.com/zhom/vicevox-mcp
```

The extension adds the server and the skill. To add the server only:

```sh
gemini mcp add --transport http --scope user vicevox https://mcp.vicevox.com/mcp
```

On the first call ViceVox opens in your browser. `/mcp auth vicevox` signs in again.

### ChatGPT

On chatgpt.com, go to Plugins, select the plus button, then Add custom MCP server. Name it
ViceVox, paste the server URL and set authentication to OAuth. Select Create as a plugin, then
install it from your plugins and sign in.

### VS Code

Run Chat: Open Customizations and select MCP Servers. Select Add Server, choose HTTP, paste the
server URL and enter the ID `vicevox`.

### Windsurf

Add the server to `~/.codeium/windsurf/mcp_config.json`:

```json
{ "mcpServers": { "vicevox": { "serverUrl": "https://mcp.vicevox.com/mcp" } } }
```

### Cline

Open MCP Servers, then Remote Servers. Enter the name `vicevox`, the server URL and the transport
Streamable HTTP, then select Add Server. Or add it to `cline_mcp_settings.json`:

```json
{ "mcpServers": { "vicevox": { "type": "streamableHttp", "url": "https://mcp.vicevox.com/mcp" } } }
```

### Kiro

[Add to Kiro](https://kiro.dev/launch/mcp/add?name=vicevox&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.vicevox.com%2Fmcp%22%7D),
or add the server to `~/.kiro/settings/mcp.json`:

```json
{ "mcpServers": { "vicevox": { "url": "https://mcp.vicevox.com/mcp" } } }
```

### Any MCP client

Add a remote server with streamable HTTP and the URL `https://mcp.vicevox.com/mcp`. Most clients
read this shape:

```json
{ "mcpServers": { "vicevox": { "url": "https://mcp.vicevox.com/mcp" } } }
```

To check the connection, ask: "Who am I in ViceVox, and which accounts can I use?" This calls
`whoami` and `list_accounts`, which change nothing.

## API key

For a client without OAuth, make an API key in ViceVox settings and send it as a header:

```json
{
  "mcpServers": {
    "vicevox": {
      "url": "https://mcp.vicevox.com/mcp",
      "headers": { "Authorization": "Bearer btk1_..." }
    }
  }
}
```

## Read-only

`https://mcp.vicevox.com/mcp?tools=read` starts a read-only session. The client gets only the
tools that change nothing.

```sh
claude mcp add --transport http vicevox-read "https://mcp.vicevox.com/mcp?tools=read"
```

## What the plugin does and sends

The plugin runs no code on your computer. It gives your agent the server address and the
`vicevox` skill. The skill tells the agent to show you each public post, reply and DM before it
sends it, unless you set rules, and to ask before it deletes or undoes anything.

Your client sends each tool call and its arguments to mcp.vicevox.com. ViceVox then acts on the
social accounts that you connected. Every tool has a title and read-only and destructive hints,
so your client can ask you before a change. The
[privacy policy](https://vicevox.com/legal/privacy) says what ViceVox keeps.

## Pricing

Paid (7-day trial). Plans cost USD 29 to 399 a month.

## Links

- Website: https://vicevox.com
- MCP server docs: https://vicevox.com/docs/mcp
- Setup for each agent: https://vicevox.com/agents
- Privacy: https://vicevox.com/legal/privacy
- Terms: https://vicevox.com/legal/terms
- Support: contact@vicevox.com

ViceVox is not affiliated with the social platforms it works on.

## License

The files in this repository are under the [MIT license](LICENSE). The ViceVox service has its
own [terms](https://vicevox.com/legal/terms).
