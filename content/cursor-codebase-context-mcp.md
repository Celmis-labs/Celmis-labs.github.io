Cursor indexes the folder you have open. To give its agent context about every repository your team has, add a remote MCP server that answers from an index of all of them. Celmis is such a server, run on your own machine: Cursor connects with the address alone and signs in through the browser, and an optional plugin package adds skills, hooks and a read-only subagent.

## Option 1: add the server by address

Any client with remote (HTTP) MCP support can connect with the address. The generic entry from the Celmis documentation is:

```json
{"mcpServers": {"celmis": {"url": "https://celmis.example.com/backend/mcp/"}}}
```

The address is shown in the web app under Settings, MCP. The file and field names depend on the client, so put the entry where Cursor's own MCP settings expect it.

Cursor connects with OAuth (authorization code with PKCE) in the browser. You sign in to Celmis as usual, pick a workspace and press Allow. The client gets an access token for one hour and a refresh token that rotates on every use.

## Option 2: the Cursor plugin package

Every running Celmis serves a plugin package built for its own address. No sign-in is needed to download it, because the zip holds only public content and the server's address, never a token.

```text
https://celmis.example.com/backend/client-plugins/cursor.zip
```

The server refuses to build a package for an address that is not https, except on localhost. It can also be built from a clone of the product repository with `packaging/build_plugins.py`.

The package comes as a marketplace folder, `celmis-marketplace/`, with the plugin in `plugins/celmis-code/`. In Cursor a plugin comes from a marketplace, which is a Git repository holding `.cursor-plugin/marketplace.json`. So the steps are:

1. Unzip the package.
2. Put the `celmis-marketplace/` folder at the root of a repository your team controls. It holds your server's address and nothing secret. Keep the repository private if the address is not public.
3. Import it, or add it as a team marketplace.
4. Install `celmis-code`.

Installing a plugin from a local folder is unconfirmed. The Celmis documentation says so because Cursor's plugin reference does not describe it. These client facts were read in the published documentation on 9 December 2026.

## What the Cursor package contains

| Part | In the Cursor package |
|---|---|
| Manifest | `.cursor-plugin/plugin.json` |
| Skills `celmis-search` and `celmis-docs` | yes |
| MCP server `celmis` (`mcp.json`) | yes |
| Hooks (`hooks/hooks.json`, `hooks/celmis_hook.py`) | yes |
| Subagent `celmis-explore` | yes, `readonly: true` |
| Marketplace file | `.cursor-plugin/marketplace.json` |

No package has a token, a header or an auth setting.

The hooks are one script, standard library only. It always exits 0 and prints nothing when anything goes wrong, because a hook must never be the reason a session stops. In Cursor it does three things:

- **Session start.** One note as `additional_context`: the tools, how to sign in, which checkout this is.
- **Before a search.** On `Grep` and `Shell`, a one-time nudge when the search looks like a symbol lookup. It is sent as the `agent_message` of an allow answer, which never blocks. Whether Cursor shows that message to the agent is unconfirmed. Cursor treats a permission hook with no answer as a block, so the hook always answers.
- **After a Celmis tool.** The dirty-guard. It reads the `idx:` line and the hits of an answer and, when the answer is about the repository you have open, names the hit files that differ locally, so the agent reads them from disk.

## What does not port from the Claude Code plugin

Cursor's subagent has no tool list, only `readonly: true`. It inherits the MCP tools of the session, so it can call any tool the session can, though it cannot write.

Cursor has no plugin options. The Claude Code plugin warns when its server address is not set. The Cursor package cannot know that, so its start-up note names the tools and says how to sign in if they are missing.

## What Cursor's agent can ask

The skills teach one order of work:

```text
repos -> find -> outline -> read_symbol -> refs
```

`repos` lists what you can read and how fresh each index is. `find` locates a symbol across repositories. `outline` shows a file. `read_symbol` returns one body. `refs` returns callers, callees or importers. Beside them sit `grep` for literals and config keys, `map` for layout, `howto` for "do it like service X", and `brief` then `skills` at the start of a task for the workspace's own checklists and API examples.

Every answer starts with the commit it describes:

```text
idx: <repo> <branch>@<sha> <age> fresh|STALE|unknown
```

Line numbers refer to that revision. `STALE` means the remote has moved on since the index was built.

One call searches at most 41 repositories. `grep` pages through the rest with a cursor, and `find` says how many it searched and takes `repo=` to target one. The complete tool list is on the [MCP page](/mcp/), and the reasoning behind a codebase server is in [an MCP server for your codebase](/mcp-server-for-codebase/).

## If the browser says the connection is not allowed

Browser sign-in follows the same gate as self-service tokens. It opens for a person when one of these is true:

- `CELMIS_MCP_SELF_SERVICE` is on;
- a superadmin issued a grant for that person;
- the person may issue tokens.

Otherwise the consent page tells you to ask an administrator. A client whose administrator turned browser connections off needs a token in the client's own MCP settings. A superadmin issues one per person, with an explicit list of repositories:

```bash
docker compose exec api analyzer mcp issue-token \
  --user dev@example.com --workspace acme --repos 'acme/shop-*' --days 30
```

Connections you approved are listed in the web app under Settings, MCP, Connected apps, each with a Revoke button.

## What it does not do

- It does not replace Cursor's own index of the open folder. For files you are editing, local search is right, and the dirty-guard says so.
- It does not resolve calls between repositories. Across repositories `refs` is a word search, stopped at 20 repositories, and the answer says it is a heuristic. Contract links are used in [pull-request review](/breaking-change-detection-across-repositories/).
- It does not give the agent more than you have. A repository you may not read is absent in every tool.
- It does not run in a vendor's cloud. There is no hosted edition. The server runs under `docker compose` on one machine of yours, and model calls go only to the providers you configured.

## FAQ

### Is there a one-click install for Cursor?

Not in the documentation we can stand behind. A Cursor plugin comes from a marketplace repository, and installing from a local folder is unconfirmed, so the reliable short path is adding the server by address.

### Does the plugin contain my token?

No. No package has a token, a header or an auth setting, and the zip can be downloaded without signing in.

### What does this cost?

Celmis is free for up to five people, MCP server included. Above that, Team is $15 and Business $29 per seat a month, billed yearly, on the [pricing page](/pricing/).

To install the server, start with the [guide](/docs/guide/#quick-start). The same setup for [Claude Code](/claude-code-codebase-context-mcp/) and [Codex](/codex-codebase-context-mcp/) has its own page. More pages like this are under [guides](/guides/).
