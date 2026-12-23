To understand an undocumented legacy codebase, ask it questions and insist that every answer points at a file and a line you can open. Celmis indexes the repositories on your own server, answers questions across them with `file:line` citations, and then checks each citation against the files on disk before it shows a verdict. It can also generate documentation from the code, and each generated document records which commit and which model produced it.

## Step 1: index it and see what was read

Connect the repositories under **Connections** with a GitHub, GitLab or Bitbucket token, then add them under **Repositories, Add**. Indexing builds two things from the same checkout: a symbol graph of definitions, calls and imports, and embeddings, which are what question answering retrieves.

Legacy code is often in a language nobody on the team writes any more. So check what parsed before you trust an answer:

```bash
docker compose exec api analyzer graph-stats <repo>
```

Twenty-four languages parse into the graph, 1C:Enterprise among them, plus infrastructure files such as Dockerfile, docker-compose, Helm, Kubernetes manifests, Terraform and CI workflows. `graph-stats` shows how many symbols and edges were read, by kind. In pull-request review, a changed file in a language without a parser is reported, not silently skipped.

## Step 2: ask, and read the citations

Group the repositories of one system into a project and ask the project. The answer streams as it is written and quotes code from as many repositories as the project holds.

There are three places to ask:

- the chat in the web app;
- the command line, `analyzer ask` for one question or `analyzer chat` for a session;
- a coding agent over MCP, with the `ask` tool.

```bash
docker compose exec api analyzer ask "<question>" --repo <repo>
```

Because infrastructure files are in the same index, a question can cross from a function to the service definition that runs it.

Answers quote only code the asker is allowed to see. That is what makes it safe to give the chat to a new joiner, a project manager or a contractor. Secret files such as `.env` and keys are never read into a question sent to the model.

## The citation check

A model can write a confident sentence with a precise link to a line that does not exist. For onboarding that is the worst failure, because the reader has no way to know.

So after an answer is generated, the question API behind the web chat re-checks every citation against the real files on disk. Each one gets a status:

| Status | Meaning |
|---|---|
| `ok` | The file exists, the line is in range, and a quoted block, if there is one, has at least one line that occurs in the file |
| `missing_file` | The file does not exist in the repository |
| `bad_line` | The line number is outside the file |
| `unknown_repo` | No indexed repository contains this path |
| `not_in_context` | The file was not part of what the model was shown |
| `fabricated_snippet` | The quoted code does not occur anywhere in the cited file |

The last status exists because of a real case, recorded in the source. A model once wrote a function that existed in no repository, numbered its lines 1 to 3 and hung it under a real path. The file existed and line 1 was in range, so the older checks passed. The snippet check now compares the quoted block with the file.

Two limits are stated in the same place. The check reports, it does not rewrite: answers are streamed, so the text has reached you before it can be checked, and the verdict is shown next to the message. And the snippet check is deliberately conservative. It flags a block only when not one of its substantive lines occurs in the file. A partial quote or a re-indented quote passes. Only wholesale invention fails.

## Step 3: generate documentation you can date

Asking is good for one question. A new team member also needs something to read. Celmis generates technical documentation from the code: module PRDs, feature documents and integration guides.

```bash
docker compose exec api analyzer generate <owner/name>
```

Each generated document carries a provenance block in its front matter:

| Field | Says |
|---|---|
| `generated_by` | `celmis` |
| `version` | The running version |
| `generated_at` | When it was written |
| `commit` | The revision it was generated from |
| `engine`, `model` | What wrote it |
| `research_calls` | How many lookups the writer made against the index |

The last field is the honest one. A document written from one prompt with no lookups should be weighed differently from one written after many queries against the index. A zero there tells you the text was not researched.

Generated notes sit beside the cards a team writes itself. A card has a status, and only `verified` counts as checked. Only a person can verify a card. A card whose objects changed after its source commit reads `needs-review`. An agent can search all of it with the `docs` tool.

The documents are yours to keep, and they keep working after any subscription ends. Why generated documentation fails differently from a wiki is argued in [documentation that goes stale loudly](/writing/documentation-that-goes-stale-loudly/).

## What it does not do

- It does not recover why a decision was made. A generator reads what the code does. The incident behind a retry was never in the code.
- It does not rewrite an answer that failed the citation check. It shows the verdict, and you decide.
- It does not answer from an unindexed repository. If answers cite nothing, the repository is probably not indexed, or is indexed without embeddings. The Repositories page shows the state of each.
- It does not follow every call between repositories. In questions, lookups across repositories match names, which is a heuristic. Contract links between repositories are used in [pull-request review](/breaking-change-detection-across-repositories/).
- It does not include a model or a hosted edition. You run it under `docker compose` on one machine with your own provider key, or with a local model as in [AI code review with local models](/ai-code-review-local-models/).

## FAQ

### How do I know an answer about old code is not invented?

Every claim carries a file and a line, and each citation is checked against the files after the answer is written. A citation that fails is marked with the reason, such as a line outside the file or quoted code that is not there.

### Can non-engineers ask questions?

Yes. The `viewer` role can read, and answers quote only code that person is allowed to see. How a product owner or analyst works with it is on [ask the code without reading it](/ask-the-code-for-product-owners/). For the next step, changing the code, see [start from the callers](/changing-legacy-code-callers-first/).

### What does it cost to try?

Celmis is free for up to five people, and you pay your own model provider. Plans above that are on the [pricing page](/pricing/).

Installation takes three commands and is in the [guide](/docs/guide/#quick-start). To give the same index to a coding agent, see the pages for [Claude Code](/claude-code-codebase-context-mcp/), [Cursor](/cursor-codebase-context-mcp/) and [Codex](/codex-codebase-context-mcp/). For the search side, see [cross-repository code search](/cross-repository-code-search/) and [code intelligence platform](/code-intelligence-platform/). More pages like this are under [guides](/guides/).
