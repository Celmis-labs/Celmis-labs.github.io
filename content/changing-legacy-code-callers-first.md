To change legacy code safely, start from three answers before anyone edits a line: who calls the code you are about to change, what it depends on, and which of those dependencies have known vulnerabilities. Celmis builds one symbol index over all of a team's repositories with tree-sitter, without a model, so each of those answers is a lookup with file and line. A coding agent gets the same index over MCP, and the pull-request review checks the change against the other repositories that consume it.

Understanding an unfamiliar codebase is a different job, covered in [understand an undocumented legacy codebase](/onboarding-legacy-codebase/). This page is about the moment after that: you know roughly what the code does, and now it has to change.

## Before the change: callers, surface, owner

The index holds a graph of definitions, calls and imports for each repository. Twenty-four languages parse into it, 1C:Enterprise among them, plus Dockerfile, docker-compose, Helm, Kubernetes manifests, Terraform and CI workflows. Check what was read before you rely on it:

```bash
docker compose exec api analyzer graph-stats <repo>
```

Then ask the index rather than grepping. These are the MCP tools a person or an agent uses at this step:

| Tool | Answers |
|---|---|
| `refs` | who calls a symbol, what it calls, who imports it |
| `get_api_surface` | the HTTP handlers a service actually exposes |
| `find_consumers` | which repositories of a project use a symbol by that name, including ones nobody cloned |
| `get_owner` · `list_deprecations` | who owns a file; what is on the way out and who still uses it |

Inside one repository `refs` reads the graph, so a caller it returns is a real call. Across repositories it matches the name in at most five sibling repositories, or 20 counting shared ones, and the answer says so. `find_consumers` matches names too. Treat both as a list of places to look, not as proof that a call reaches this definition.

`grep` is still there for literals: a config key, a log line, an error message.

## Before the change: dependencies

Legacy code usually comes with legacy dependencies. The dependency audit runs each ecosystem's own auditor and OSV, and no language model decides what is vulnerable. `get_dep_audit` returns the last audit and `list_dep_findings` its findings, worst first. `export_sbom` writes a CycloneDX 1.5 SBOM per repository with the known vulnerabilities in the same file. A scan that found nothing says it was performed, so "checked and clean" is never confused with "not checked". The details are on the [SBOM and dependency audit page](/self-hosted-sbom-dependency-audit/).

## During the change: give the agent the same map

An agent editing old code is only as careful as the context it has. Connected over MCP, Claude Code, Cursor or Codex call `find`, `outline`, `read_symbol` and `refs` instead of reading whole files. A typical answer is 40 to 150 tokens, and on three real services the same requests cost about 85% fewer tokens than grepping and reading files. The setup for each client is on the pages for [Claude Code](/claude-code-codebase-context-mcp/), [Cursor](/cursor-codebase-context-mcp/) and [Codex](/codex-codebase-context-mcp/).

The useful instruction to the agent is short: list the callers first, then change the code, then show which callers you checked.

## At review: the contract check

A rewrite fails late when a consumer nobody remembered calls the old route. The pull-request review knows the contracts between repositories. At indexing time Celmis records which routes a service serves and which other repositories call them. In review it compares the old and the new definition and names each consumer in another repository with file and line. A route moved from `/invoices/{invoice_id}` to `/v2/invoices/{invoice_id}` becomes a finding that lists the frontend file and the batch job that still call the old path. An opt-in commit status, `celmis/breaking-change`, can hold the merge.

The worked example, the severity rules and how other reviewers find consumers are on the [breaking-change detection page](/breaking-change-detection-across-repositories/).

Two more things matter for old code at review. A changed file in a language without a parser is reported, not silently skipped. And a Jira task linked to the pull request can be checked against its acceptance criteria, as described in [Jira context for code review](/jira-context-for-code-review/).

## Rewriting instead of changing

For a rewrite, the same tools give the inventory the new service must cover. `get_api_surface` lists the handlers the old service exposes today, not the ones in its outdated specification. `refs` and `find_consumers` list who uses them. The breaking-change check on each pull request then tells you which consumers still point at the old contract. A plan built this way starts from a list of callers rather than from memory.

## What it does not do

- It does not prove calls between repositories outside review. In `refs`, `find_consumers` and questions, names are matched across repositories, and only `refs` labels its answer as a heuristic.
- It does not prove every route link. A consumer that calls a matching path without a host the index can tie to the owner is marked weak and does not count towards severity. A URL assembled at run time may not be found at all.
- It does not say why the old code is the way it is. The incident behind a strange retry was never in the code.
- It does not change code by itself. The agent you connect does the editing, in your checkout, under the scopes you grant it at sign-in.
- It does not include a model or a hosted edition. It runs under `docker compose` on one machine with your own provider key or a local model.

## FAQ

### Does it work on a language nobody writes any more?

If the language is one of the 24 that parse, yes. `graph-stats` shows what was read. A changed file in a language without a parser is reported in review rather than skipped.

### Can the business side see the impact too?

Product owners and analysts can ask the same index in plain language with a read-only account. That is described in [ask the code without reading it](/ask-the-code-for-product-owners/).

### What does it cost?

Celmis is free for up to five people, and you pay your own model provider. Plans above that are on the [pricing page](/pricing/).

Installation takes three commands and is in the [guide](/docs/guide/#quick-start). For the search side, see [cross-repository code search](/cross-repository-code-search/) and [code intelligence platform](/code-intelligence-platform/). More pages like this are under [guides](/guides/).
