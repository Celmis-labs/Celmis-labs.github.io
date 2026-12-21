An MCP server for your codebase gives a coding agent such as Claude Code, Cursor or Codex answers about every repository your team has, not only the one checked out on the laptop. The agent asks where a symbol is, reads its body and sees who calls it, and gets back short text with a file and a line. Celmis serves this from your own server: one endpoint, 64 tools, 47 of them read-only, and a browser sign-in.

## What an agent is missing without one

A coding agent works in one checkout. It can grep that checkout well. It cannot see the service next door, the shared library in another repository, or the client that still calls the endpoint it is about to change.

People solve this by asking a colleague. An agent guesses. A codebase MCP server replaces both with a lookup.

What the agent gets, in the order it usually works:

| Step | Tool | Answer |
|---|---|---|
| What can I read? | `repos` | repositories, access level, how fresh each index is |
| Where is it? | `find` | ranked symbols across repositories |
| What is in this file? | `outline` | symbols of a file or a directory |
| Show me the code | `read_symbol` | one function or class body |
| Who uses it? | `refs` | callers, callees or importers |
| Where is this literal? | `grep` | literals and config keys in committed text |
| How is this laid out? | `map` | directories by how much code they hold |

Beside these sit `ask` for a written answer, `howto` for "how does this service do auth", and `brief` and `skills` for the team's own checklists and examples. More of them are on the [MCP reference page](/mcp/).

## A worked example

Connect Claude Code with one command. The address is your own server's:

```bash
claude mcp add --transport http celmis <address>/mcp/
```

Then type `/mcp`, choose `celmis` and press Authenticate. The browser opens, you sign in as usual and press Allow.

Now the agent can follow a symbol without a checkout. Every answer starts with a line that says which commit it describes:

```text
idx: <repo> <branch>@<sha> <age> fresh|STALE|unknown
```

An answer from `find`, `outline` or `read_symbol` that has hits ends with the call to make next, with the arguments filled in:

```text
next: read_symbol repo=<slug> name=<name> path=<path> (body)
```

After `find` the next call is `read_symbol` for the best hit. After `read_symbol` it is `refs` for the callers. The agent does not have to plan the chain. It reads the last line and makes the call.

The `idx:` line matters for a different reason. Line numbers belong to the indexed commit, which can differ from the local checkout. When the remote has moved on, the line says `STALE`. For files being edited, the agent should use local search. The Claude Code plugin checks this in a hook and marks such files `[stale-locally]`.

## Read-only tools and write tools

Of the 64 tools, 47 only read. The other 17 change something: `add_repo`, `review_pr`, `index_repo`, `generate_docs` and `set_budget` are examples.

Write tools need a write scope that a default token does not carry. A read client does not see them in its tool list at all, and a call by name is refused.

For most agent work the read set is the right set. Give a write scope only to a client that has a reason to start reviews or audits.

## Sign-in and access

There are two ways in.

- **Browser sign-in.** The client opens the browser, the person signs in and allows the connection. The client receives an access token that lasts an hour and a refresh token that rotates on every use. Nothing is copied by hand. The superadmin decides who may connect this way.
- **A personal token**, for CI and other places without a browser. A superadmin issues it for one person, with an explicit list of repositories and an expiry.

In both cases the agent has the rights of a person, not of the server. A repository that person may not read does not exist for the agent: naming it answers like a name that is not there. Paths denied by an access rule never appear in any tool. Secret files such as `.env` and keys are never searched. Every call is audited.

It works with Claude Code, claude.ai and Claude Desktop, Codex, Cursor, VS Code and any client with remote MCP. Plugins for Claude Code, Codex and Cursor add two skills and hooks.

## How it differs from a memory server

A memory server stores what was said in a conversation: preferences and decisions. A codebase server stores nothing of the kind. It answers from an index that is rebuilt when the code changes.

The practical difference is who is right after a merge. A note that a function has three callers can be wrong the next day, and nothing tells the note. An index answer carries its commit on the first line and says when it is stale.

The two are not rivals. Run a memory server for the decisions and a codebase server for the code. The full argument is in [the essay on memory and code knowledge](/writing/remembering-the-conversation-is-not-knowing-the-code/).

## What it does not do

- It does not remember conversations. There is no memory tool in it.
- It does not give the agent a second copy of your repositories. There is one index, and the web app, the reviewer and the agent all read it.
- It does not resolve calls between repositories. Across repositories, `refs` and `find_consumers` match the name in each repository. That is a heuristic, and the `refs` answer says so. The contract links, routes and packages, are used by pull-request review.
- It does not run in a vendor's cloud. There is no hosted edition. You run it under `docker compose` on one machine, and the endpoint is yours.
- It does not see uncommitted work. It reads the indexed commit.
- It does not merge anything. Even with a write scope, the fix flow ends at an open pull request.

## FAQ

### Does my code leave the network when an agent uses it?

The index and the endpoint are on your server. The only outbound calls are to the model provider you configure, for tools such as `ask` that write an answer with a model.

### Do I need a token to connect Claude Code or Cursor?

No. A browser sign-in is enough, and a token is for CI and other headless use.

### Can I limit an agent to some repositories?

Yes. A personal token names the repositories it may read, exactly or by pattern such as `acme/shop-*`. A browser sign-in follows the list the superadmin granted that person, or else the person's own access rules.

### What does it cost?

The MCP server is in the free edition, which admits five people. Above that, licences are $15 or $29 per seat a month, billed yearly, on the [pricing page](/pricing/).

Setup for each client is in the [guide](/docs/guide/) and on the [MCP page](/mcp/).
