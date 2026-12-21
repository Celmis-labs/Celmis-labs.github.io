Claude Code sees the repository it was started in. To give it context about all your repositories, connect it to an MCP server that holds an index of every one of them. With Celmis that is one command and a browser sign-in, or a plugin that also adds two skills, a subagent and three hooks.

## Option 1: one command

The address is your own Celmis server's. The web app shows it under Settings, MCP. On the bundled deployment it ends in `/backend/mcp/`.

```bash
claude mcp add --transport http celmis https://celmis.example.com/backend/mcp/
```

Then, inside Claude Code:

1. Type `/mcp`.
2. Choose `celmis`.
3. Press Authenticate. The browser opens.
4. Sign in as usual, pick the workspace and press Allow.

To have the connection in every project, add `--scope user` to the command. No token is copied.

If the consent page says the connection is not allowed, the server's administrator has not opened browser connections for you. It opens when `CELMIS_MCP_SELF_SERVICE` is on, when a superadmin issued a grant for you, or when you may issue tokens yourself.

## Option 2: the celmis-code plugin

The plugin connects the same endpoint and teaches Claude Code how to use it. Add the marketplace first, then install, one command at a time, at the Claude Code prompt:

```text
/plugin marketplace add Celmis-labs/Celmis
```

```text
/plugin install celmis-code@celmis
```

The same two commands work from a plain terminal as `claude plugin marketplace add Celmis-labs/Celmis` and `claude plugin install celmis-code@celmis`.

Installing from a terminal does not ask for the server address. If nothing asked, run this inside Claude Code:

```text
/plugin configure celmis-code@celmis
```

It asks for two values. Give the address with `https://`, no trailing slash and no `/mcp`, for example `https://celmis.example.com/backend`. Leave the token field empty: the browser sign-in needs no token. Without a token, the start-up note says the tools are not available and the Grep nudge stays off. The tools and the dirty-guard still work after sign-in. Restart Claude Code, run `/mcp`, choose `celmis` and press Authenticate.

Do not also run `claude mcp add` when you use the plugin. The agent then gets two Celmis servers.

## What the plugin adds, and where it keeps things

| Part | What it does |
|---|---|
| Skill `celmis-search` | The order of work: `repos`, `find`, `outline`, `read_symbol`, `refs`, with `grep` for literals and `brief` then `skills` at the start of a task |
| Skill `celmis-docs` | Read a service's documentation before a change and update its cards in the same commit |
| Subagent `celmis-explore` | Open-ended exploration that keeps search output out of the main conversation |
| Hooks | A start-up note, a one-time nudge when a Grep looks like a symbol search, and the dirty-guard |

The dirty-guard solves a real problem. An index answer describes a commit, and your checkout may differ. The hook compares the two and adds `[stale-locally] <file>` to an answer when a cited file has local changes, so the agent reads that file from disk.

The address is not a secret. Claude Code writes it under `pluginConfigs` in `~/.claude/settings.json`. A token, if you give one, is declared sensitive: it goes to the macOS Keychain, or to `~/.claude/.credentials.json` on Linux and Windows. A project's own `pluginConfigs` is ignored on purpose, so a cloned repository cannot point the plugin at another server.

Check the connection with three requests, one at a time:

```text
call celmis repos
call celmis skills
call celmis brief for: <your task>
```

## What Claude Code can ask after connecting

A client that asks for no scopes gets read access. The consent page also offers the write scopes your role allows; `write:docs` is ticked there and the others are not, so untick it for a strictly read-only session. The code-reading tools are short and budgeted:

| Tool | Answers |
|---|---|
| `repos` | which repositories you can read, at what level, how fresh |
| `find` | ranked symbol search across your repositories |
| `outline` | the symbols of a file or a directory |
| `read_symbol` | one symbol's body from the indexed commit |
| `refs` | callers, callees or importers |
| `grep` | a literal or regex in committed text |
| `ask` | a written answer from the question pipeline, which costs one model call |
| `howto` | the code to copy for "do it like service X", with variable names and never values |
| `brief`, `skills` | the workspace's own skills, checklists and API examples for a pasted task |

Every answer starts with a line that names the commit it describes:

```text
idx: <repo> <branch>@<sha> <age> fresh|STALE|unknown
```

Answers are cut to a token budget. The list of the code-reading tools alone is about 1,500 tokens, and a `find`, `outline`, `read_symbol`, `refs` or `grep` answer is typically 40 to 150 tokens. On three real services, the same three requests cost about 85% fewer tokens than grepping and reading whole files.

The full list of 64 tools and what a write scope opens is on the [MCP page](/mcp/). Why an index differs from a memory server is covered in [an MCP server for your codebase](/mcp-server-for-codebase/).

## When you need a token instead

A token is the fallback for a server without browser connections, and for CI. It belongs to one person and names the repositories it reaches. A superadmin issues it under Administration, MCP tokens, or on the server:

```bash
docker compose exec api analyzer mcp issue-token \
  --user dev@example.com --workspace acme --repos 'acme/shop-*' --days 30
```

The plugin does not send a token to the server. For a token connection, write your own server entry with a `headersHelper`, as the plugin's README shows, and disable the plugin's entry. Never put a token in a shell command. A refused token answers HTTP 401 with the sentence "The token was not accepted: it is unknown, revoked or expired".

## What it does not do

- It does not see uncommitted work. Answers come from the indexed commit, which is why the `idx:` line and the dirty-guard exist.
- It does not resolve calls between repositories. Across repositories `refs` matches the name, which is a heuristic, and the answer says how many repositories it looked in. Contract links are used by [pull-request review](/breaking-change-detection-across-repositories/).
- It does not widen anyone's access. A repository you may not read is absent, and naming it answers like a repository that does not exist.
- It does not return secrets. Files such as `.env` and keys are never searched, and `howto` returns names, not values.
- It does not run in a vendor's cloud. There is no hosted edition, so you need a Celmis server under `docker compose` first.

## FAQ

### Do I need a token to connect Claude Code to Celmis?

No. Run the `claude mcp add` command, type `/mcp` and press Authenticate, and the sign-in happens in the browser. A token is only for servers without browser connections and for headless use.

### Is the plugin required?

No. The one command is enough to connect. The plugin adds the two skills, the subagent and the hooks.

### What does it cost?

The MCP server is part of the free edition for up to five people. Paid plans start at $15 per seat a month, billed yearly, on the [pricing page](/pricing/).

Server installation is in the [guide](/docs/guide/#quick-start). The same setup for other clients is on the pages for [Cursor](/cursor-codebase-context-mcp/) and [Codex](/codex-codebase-context-mcp/). More pages like this are under [guides](/guides/).
