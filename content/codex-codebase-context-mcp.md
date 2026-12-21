Codex works in the checkout it was started in and searches it with the shell. To give it context about all your repositories, connect it to an MCP server that answers from an index of every one of them. Celmis ships a Codex plugin package for this: the MCP server entry, two skills and hooks, built for your own server's address, with sign-in in the browser.

## Get the package for your server

A package carries the address of one Celmis server in its `mcp.json`. The Agent Plugins standard allows no variable in that address, so the package is built per server. There are two ways to get it.

Download it from your own server. No sign-in is needed, because the zip holds only the skills, the hook script, the manifests and the server's own address, never a token:

```text
https://celmis.example.com/backend/client-plugins/codex.zip
```

Or build it from a clone of the product repository:

```bash
python packaging/build_plugins.py --client codex --url https://celmis.example.com/backend --out ./celmis-codex --marketplace
```

`--url` is the address the web app's MCP settings show, without `/mcp/`. The server refuses to build a package for an address that is not https, except localhost, and answers 409.

## Install it in Codex

The `codex` package comes as a marketplace folder, which is what Codex's install command takes:

```bash
unzip celmis-code-codex.zip            # gives celmis-marketplace/
codex plugin marketplace add ./celmis-marketplace
codex                                   # then type /plugins, install celmis-code, start a new session
```

Then sign in. A plugin may ask during install or at first use. If the Celmis tools answer that you are not signed in, run `codex mcp login <server>`. The server name a plugin's server gets is unconfirmed in Codex's documentation, so use the name Codex shows for it.

The sign-in itself happens in the browser on your Celmis server. You sign in as usual, pick a workspace and press Allow. The client gets an access token for one hour and a refresh token that rotates on every use.

## Review and trust the hooks

This step is specific to Codex and easy to miss. Codex does not run a plugin hook until you have reviewed and trusted it:

- in the CLI, type `/hooks`;
- in the desktop app, open Settings, Hooks.

A changed script needs a new review. The hooks need `python3` on the `PATH` and a POSIX shell. On Windows this is unconfirmed, because the package sets no `commandWindows`.

There is one more caveat, stated as found. One Codex document says plugin hooks work only for plugins installed manually in the desktop app, and another does not mention the limit. If the hooks do not run, the skills and the MCP server still work.

What the hooks do in Codex:

| Hook | Behaviour |
|---|---|
| Session start | One note: the tools, how to sign in, which checkout this is |
| Before a search | On `Bash`, a one-time nudge when `rg`, `grep` or `git grep` looks for a symbol |
| After a Celmis tool | The dirty-guard: names the files an answer cites that differ in your checkout |

Codex's search is the shell, not a Grep tool. So the nudge reads the command line of `rg`, `grep`, `egrep`, `fgrep`, `git grep`, `ag` and `ack` and says nothing about other commands.

## What the Codex package has and lacks

| Part | In the Codex package |
|---|---|
| Manifest | `plugin.json` plus `extensions.com.openai.interface` |
| Skills `celmis-search` and `celmis-docs` | yes |
| MCP server `celmis` (`mcp.json`) | yes |
| Hooks | yes |
| Subagent `celmis-explore` | no |
| Marketplace file | `.agents/plugins/marketplace.json` |

There is no subagent for Codex. Its custom agents are TOML files in `~/.codex/agents/`, and its documentation does not say a plugin may bundle one. Codex also documents no tool allowlist for an agent, so the Claude Code plugin's list of allowed tools has no equivalent.

These facts about Codex were read in its published documentation on 9 December 2026.

## What Codex gains

The `celmis-search` skill teaches the order: `repos`, `find`, `outline`, `read_symbol`, `refs`. With it, Codex can answer questions that a shell search of one checkout cannot:

- which repositories exist and how fresh each index is (`repos`);
- where a symbol is defined across all of them (`find`);
- the body of one function, read from the indexed commit (`read_symbol`);
- who calls it (`refs`);
- how another service connects to its database or authorises requests, as code to copy with variable names and never values (`howto`);
- what the team's own checklists and API examples say about the task at hand (`brief`, then `skills`).

The `celmis-docs` skill tells the agent to read a service's documentation before a change and to keep it current in the same commit as the code.

Every answer begins with the revision it describes:

```text
idx: <repo> <branch>@<sha> <age> fresh|STALE|unknown
```

Answers are short by design. A `find`, `outline`, `read_symbol`, `refs` or `grep` answer is typically 40 to 150 tokens, with a hard ceiling of about 4,000. The full tool list is on the [MCP page](/mcp/). The case for a code index next to an agent is made in [an MCP server for your codebase](/mcp-server-for-codebase/).

## If sign-in is refused

The server must allow browser connections. That is the case when `CELMIS_MCP_SELF_SERVICE` is on, when a superadmin issued a grant for you, or when you may issue tokens. Otherwise the consent page says to ask an administrator.

Where browser connections stay off, a client needs a token in its own MCP settings. Tokens are per person and name the repositories they reach:

```bash
docker compose exec api analyzer mcp issue-token \
  --user dev@example.com --workspace acme --repos 'acme/shop-*' --days 30
```

The Celmis documentation does not describe token setup for Codex, so follow Codex's own MCP documentation.

## What it does not do

- It does not see uncommitted work. Line numbers belong to the indexed commit, and the dirty-guard names files that differ locally.
- It does not resolve calls between repositories. Across repositories `refs` matches the name, a heuristic. Contract links between repositories are used in [pull-request review](/breaking-change-detection-across-repositories/).
- It does not guarantee the hooks run. They depend on Codex's trust step and on a POSIX shell.
- It does not widen access. A repository you may not read is absent, and secret files are never searched.
- It does not exist as a hosted service. You run Celmis under `docker compose` on one machine first.

## FAQ

### Does the Codex plugin need a token?

No. No package has a token, a header or an auth setting. Codex signs in to the server in the browser.

### Why do the hooks not fire?

Codex runs a plugin hook only after you review and trust it under `/hooks` or Settings, Hooks. A changed script needs a new review, and the skills and MCP server work without the hooks.

### Is this in the free edition?

Yes. The MCP server is in the free edition for up to five people, and paid plans are on the [pricing page](/pricing/).

Install the server with the [guide](/docs/guide/#quick-start). The same setup exists for [Claude Code](/claude-code-codebase-context-mcp/) and [Cursor](/cursor-codebase-context-mcp/). More pages like this are under [guides](/guides/).
