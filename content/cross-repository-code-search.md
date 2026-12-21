To search and ask questions across multiple repositories, index all of them into one place and query that index, not each checkout in turn. Celmis does this on your own server: a question is answered from several repositories at once, and every claim in the answer carries a file and a line. Between repositories it follows contracts in pull-request review and matches names in questions.

## Why one index and not many checkouts

A grep has one repository open. A question about a system rarely stays in one. "Who calls this endpoint", "where is this topic name set", "which service owns this table" all cross a boundary.

Celmis reads every connected repository once. Indexing builds two things from the same checkout:

- a symbol graph of definitions, calls and imports, built with tree-sitter and no model;
- embeddings in Qdrant, which are what question answering retrieves.

Repositories come from GitHub, GitLab or Bitbucket through a token. A repository of 120,000 symbols takes about a minute to index on four cores. There is no limit on the number of repositories. One installation runs with 39.

## How a question is answered

You group repositories into a project and ask the project. The answer streams as it is written and quotes code from as many repositories as the project holds, with `file:line` citations.

Two rules apply to every answer:

- **Access.** An answer quotes only code the asker may read. A repository the asker cannot see is absent, and denied paths inside a visible repository are refused at the source.
- **Secrets.** Secret files such as `.env`, keys and `secrets/` are hidden from every tool, whatever the access rules say.

A question can be asked from three places: the chat in the web app, the command line (one repository at a time), and a coding agent over [MCP](/mcp/).

## A worked example

From the server, one question with a cited answer:

```bash
docker compose exec api analyzer ask "<question>" --repo <repo>
```

From a coding agent, the search tools are `find` for symbols and `grep` for literals and config keys. `grep` covers every repository the caller can read, 41 per call, and its cursor continues into the next 41. `find` searches the first 41, says so, and takes `repo=` for the others. Every answer from these tools has the same documented shape. The first line says which revision the line numbers belong to:

```text
idx: <repo> <branch>@<sha> <age> fresh|STALE|unknown
```

A list that was cut ends with a line that says how much is left and how to get it:

```text
… +N more · cursor=<token> · narrow with <hint>
```

`STALE` means the remote has moved on since the index was built. The answer tells you that before you act on a line number. Pass the cursor back and you get the next page.

To ask who uses a symbol outside its own repository, an agent calls `refs`. Inside one repository it returns callers, callees or importers from the graph. In sibling repositories it returns text mentions and says so.

## What contract links add in review

Search answers "where is this name". Review needs a harder answer: "what breaks if this changes". For that, Celmis records facts about each repository at indexing time:

- the HTTP routes it serves and the routes it calls;
- the packages it publishes and the packages it imports.

These are recorded for Python, TypeScript and JavaScript, Go and Java. They are the contracts between repositories.

When a pull request removes a route or a function, removes a parameter or makes one required, or changes a route's method or path, the review names every consumer in the workspace's other repositories, with file and line. This step makes no model call, and it does not match on a bare function name.

A link is **strong** when the called host or the imported module maps to the repository that defines it. Only strong links raise severity. A repository without these facts is reported as not checked, never as safe. An opt-in commit status, `celmis/breaking-change`, fails when strong consumers exist.

The review also flags two more things: values the change removes that other repositories still hardcode, and Compose or Kubernetes files that point at the changed repository.

## The boundary

There are two mechanisms here, and they are not equally exact.

| Surface | How it crosses a repository boundary | How exact |
|---|---|---|
| Pull-request review | contracts: routes and packages | resolved, with strong and weak links |
| Questions, `refs`, `find_consumers` | the name, looked up in each repository | heuristic; only `refs` labels it |

So a question about another repository is a name match per repository. It finds the function with that name. It does not prove that this call reaches that definition. The `refs` tool looks for mentions in at most five other repositories of its group, or 20 counting shared ones, and says when it left some out.

This is the reason the two are kept apart. A name match is good enough to read code and find your way. It is not good enough to block a merge, so the merge gate uses contracts only.

The longer story of one question that spanned a gateway and a payments service is in [the introduction to Celmis](/writing/one-question-two-repositories/).

## What it does not do

- It does not build a call graph between repositories. Contracts are resolved. Function calls across a boundary are not.
- It does not record contract facts for every language. Routes and packages are read for Python, TypeScript and JavaScript, Go and Java. The symbol graph itself parses 24 languages.
- It does not search a repository nobody connected. Unconnected code does not exist for it.
- It does not answer from a hosted service. There is no cloud edition. The index and the answers stay on the machine you run, and outbound calls go to the services you configure, such as the model provider and the Git host, and to OSV for the dependency audit.
- It does not read your local, uncommitted changes. Line numbers refer to the indexed commit.
- It does not hide what it skipped. A changed file in a language without a parser is named as such in the review.

## FAQ

### How many repositories can I search at once?

There is no limit on connected repositories. `grep` over MCP covers every readable repository, 41 per call, and a cursor pages through the rest. `find` searches the first 41 and says when it cut.

### Are the citations checked?

Yes. Citations rendered as links are re-checked against the files on disk: the file must exist, the line must be inside it and quoted code must appear there. Failures are reported beside the answer.

### Can another team ask questions about our repository without reading all of it?

Yes. Access is set per repository as none, metadata or code, and deny globs win even at code level. The other team gets answers, and the denied files are refused at the source.

### Does it need a model to index?

Not for the symbol graph, which is built with tree-sitter. The embeddings need an embedding model, and it can be a local one. A model also writes the answer, and it can be local too.

Install steps and the full feature list are in the [guide](/docs/guide/). Prices are on the [pricing page](/pricing/): free for five people, then $15 or $29 per seat a month.
