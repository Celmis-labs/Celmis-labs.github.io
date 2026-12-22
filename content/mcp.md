**Celmis serves its index to coding agents over the Model Context Protocol: one endpoint,
`/mcp/`, 64 tools, and a browser sign-in instead of a copied token.** An agent in Claude
Code, Codex, Cursor or claude.ai can find a symbol, read its body and see who calls it
across every repository it is allowed to read, without a checkout of any of them.

It is the same index the web interface reads, under the same access rules. A person who may
not read a repository cannot read it over MCP either, and every call is audited.

## Connect a client

The address is your server's, ending in `/mcp/`. The web app shows it under **Settings,
MCP**, with the steps for each client.

| Client | How |
|---|---|
| Claude Code | `claude mcp add --transport http celmis <address>/mcp/`, then `/mcp`, choose `celmis`, Authenticate |
| claude.ai and Claude Desktop | **Add to Claude** under Settings, MCP in the web app. An organisation Owner can add it for everyone |
| Codex | the `codex` plugin package from your own server, then sign in when Codex asks |
| Cursor | the `cursor` plugin package, or add a remote MCP server with the address |
| VS Code and other clients | add a remote (HTTP) MCP server with the address; a client that supports MCP authorization opens the browser itself |
| CI and other headless use | a token, below |

The browser opens, the person signs in as usual and presses Allow. The client receives an
access token that lasts an hour and a refresh token that rotates on every use. Nothing is
copied by hand.

A workspace administrator decides who may connect this way. If the browser says the
connection is not allowed, that is the setting to ask about.

## Plugins for Claude Code, Codex and Cursor

A plugin adds what the bare connection lacks: two skills that teach the agent the order of
work, and hooks that keep it honest about your local checkout.

| | Claude Code | Codex | Cursor | Other Agent Plugins clients |
|---|---|---|---|---|
| Skills `celmis-search`, `celmis-docs` | yes | yes | yes | yes |
| The MCP server entry | yes | yes | yes | yes |
| Hooks | yes | yes | yes | no |
| Subagent `celmis-explore` | yes | no | yes, read-only | no |

Every running Celmis serves the packages for its own address, with no sign-in and no token
inside:

```text
<address>/client-plugins/codex.zip
<address>/client-plugins/cursor.zip
<address>/client-plugins/agent-plugins.zip
```

The Claude Code plugin installs from the product repository's marketplace. Install steps for
each client, and what does not port between them, are in
[the client plugins document](https://github.com/Celmis-labs/Celmis/blob/main/docs/CLIENT_PLUGINS.md).

A client without a plugin still gets the skills: they are the built-in pack `celmis` of the
`skills` tool and two MCP prompts, so an agent in Gemini CLI or any other client can open
them by name.

## A token, where there is no browser

A token belongs to one person and names the repositories it may read. A superadmin issues
it under **Administration, MCP tokens**, or on the server:

```bash
docker compose exec api analyzer mcp issue-token \
  --user dev@example.com --workspace acme --repos 'acme/shop-*' --days 30
```

```jsonc
// ~/.claude.json, or .mcp.json in a project
{
  "mcpServers": {
    "celmis": {
      "type": "http",
      "url": "http://localhost:8000/mcp/",
      "headers": { "Authorization": "Bearer <the token you just minted>" }
    }
  }
}
```

For an outside client that should see one project only, a project token reaches that
project's repositories through two tools, `search_project` and `ask_project`, for one hour
to ninety days.

## What an agent can ask

**Reading code.** Short, budgeted plain-text answers, in the order an agent works:

| Tool | Answers |
|---|---|
| `repos` | which repositories this person can read |
| `find` | where a symbol is, ranked, with the call to make next |
| `outline` | what one file or directory holds |
| `read_symbol` | the body of one function or class |
| `refs` | who calls it (across repositories: matched by name) |
| `grep` | literals and config keys |
| `map` | how a repository is laid out |
| `ask` · `docs` · `inspect_external` | a written answer about the code; the documentation and knowledge cards; an external library's API |
| `howto` · `skills` · `brief` | how a repository does one thing; the team's own skills and checklists for a pasted task |

**Questions a grep cannot answer,** because a grep has one repository open and no notion of
who calls what:

| Tool | Answers |
|---|---|
| `search_symbols` | where a function or endpoint is defined, across a whole project |
| `find_consumers` | which repositories of a project use a symbol by that name, including ones you never cloned |
| `get_api_surface` | the HTTP handlers a service actually exposes |
| `get_owner` · `list_deprecations` | who owns a file; what is on the way out and who still uses it |
| `route_incident` | given a stack trace, which repository and owner it belongs to |
| `bootstrap_client` · `start_integration_walk` | what a client needs to call another team's service |
| `get_dep_audit` · `list_dep_findings` · `export_sbom` | the last dependency audit, its findings worst first, the SBOM |
| `get_review` · `list_reviews` · `list_issues` | reviews of a pull request and the issues they tracked |
| `get_spend` · `get_usage` · `get_budget` | model spend by surface and day, and the monthly cap |

`find_consumers` looks a symbol up by name in every repository of the project, including
ones the client never cloned. It is a name match across repositories, not a resolved
cross-repository call graph. The links through contracts, routes and packages, are what
pull-request review uses when it names the consumers a change breaks.

## Tools you cannot see

Sixty-four tools are registered on `/mcp/`. Forty-seven are read-only.

The seventeen that write, such as `add_repo`, `review_pr`, `index_repo`, `generate_docs` and
`set_budget`, require a write scope that a default token does not carry. They are **absent
from `tools/list`**, not merely refused when called.

That distinction matters for agents specifically. A tool that appears and then fails is an
invitation to retry, to reason about why, to try a variation. A tool that was never listed
is simply not part of the world the agent is planning in. Hiding is a stronger boundary
than refusing, and it costs the model nothing to respect.

The same reasoning runs through the rest of the access model: per repository, visibility of
`none`, `metadata` or `code`, with deny globs that win even at `code` level. Two teams can
share an integration without either being able to read the other's secrets, and the MCP
surface inherits that instead of reimplementing it. A repository another workspace shares
with yours is readable and never writable.

## A real session

One query, resolved across two repositories and two languages, from a client that has
never checked either of them out. It was recorded on an earlier release with a token scoped
to one project, so `tools/list` shows fewer tools than a personal token sees today:

```
--> initialize
<-- 200   serverInfo: { "name": "celmis", "version": "1.29.1" }

--> tools/list
<-- 200   18 tools

--> tools/call  search_symbols
          { "project_id": "083bd97a-…", "query": "SETTLEMENT_TOPIC" }
<-- 200
          {
            "query": "SETTLEMENT_TOPIC",
            "matches": [
              { "repo_slug": "…celmis-demo-gateway",
                "kind": "variable", "file": "src/contract.ts", "line": 2 },
              { "repo_slug": "…celmis-demo-payments",
                "kind": "constant", "file": "src/config.py",   "line": 9 }
            ],
            "count": 2
          }
```

![An MCP client listing the tools and resolving one symbol across two repositories](/img/mcp-cross-repo.svg)

## The stdio transport

There is also a stdio transport, without the HTTP hop:

```jsonc
{
  "mcpServers": {
    "celmis": {
      "command": "docker",
      "args": ["compose", "exec", "-T", "api", "analyzer", "mcp", "serve"]
    }
  }
}
```

**The two transports are not the same set.** stdio serves thirteen older, graph-shaped
tools such as `find_symbol`, `find_callers` and `query_graph`. Neither set is a subset of
the other, so pick the transport for the tools you want.

## What it does not do

It does not send your code anywhere. The index stays on your machine, the MCP endpoint is
yours, and the only outbound calls are the ones you configure for your model provider.

It does not keep a second copy of your repositories for the agent to read. There is one
index, and every surface reads that same one under the same rules.

## Where it is listed

The server is in the official MCP registry as `io.github.constantinemakoid/celmis`, and on
[Glama](https://glama.ai/mcp/servers/Celmis-labs/Celmis), where you can browse its tools
before installing anything.
