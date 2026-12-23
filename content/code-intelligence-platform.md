A code intelligence platform is software that reads source code into a structured index (symbols, definitions, references, dependencies) and answers questions from that index instead of from raw text. People and programs then use the same index to search, navigate, review changes and check dependencies. Celmis is a self-hosted, open-source example: it indexes all of a team's repositories once, and every tool in it reads that one index.

## What code intelligence means

Plain text search finds a string. Code intelligence knows what the string is. It can tell a function definition from a call, a route that a service serves from a route it calls, a package a repository publishes from one it imports.

That knowledge comes from parsing. A parser turns each file into a syntax tree, and an indexer keeps the parts that matter: where each symbol is defined, who refers to it, what a module imports. The result is a graph, and questions become lookups in it.

Three things follow from the graph: navigation (go to the definition, list the references), impact (see who depends on a thing before it changes) and context (hand a person or a coding agent the right lines, with file and line).

## What belongs in the category and what does not

A tool belongs here when it keeps an index of code structure and serves answers from it. The index is the test.

By that test these are in:

- code search and navigation across repositories;
- pull-request review that reads more than the diff;
- dependency inventory and vulnerability audit, because a lock file is also structure;
- context servers for coding agents;
- generated documentation that is rebuilt when the code moves.

These are not, on their own:

- a linter or a formatter, which checks one file against rules;
- a chat model with a file pasted into it, which has no index;
- monitoring and logging, which watch running services and not source;
- a hand-written wiki, which is not derived from the code. See [the essay on stale documentation](/writing/documentation-that-goes-stale-loudly/).

## The kinds of tools, with examples

Each statement below was read on the vendor's own page. The pages and the date are under Sources.

**Code search and navigation.** Sourcegraph Code Search searches code across an organisation's codebases, lists GitHub, GitLab, Bitbucket, Gerrit and Perforce as supported hosts, and describes its code navigation as resolving symbol definitions across multiple repositories. GitHub's built-in code navigation uses the open-source tree-sitter library, and its documentation describes jumping to a definition within the same repository.

**AI pull-request review.** CodeRabbit describes its product as AI code review that reviews every pull request automatically.

**Dependency and vulnerability audit.** OSV-Scanner connects a project's list of dependencies with the vulnerabilities in the OSV database that affect them. The usual output format for the inventory is a software bill of materials. CycloneDX is an OWASP bill of materials standard, published as ECMA-424.

**Context for coding agents.** The Model Context Protocol is an open-source standard for connecting AI applications to external systems. A code index served over it lets an agent ask where a symbol is and who calls it, without a checkout.

**Editor indexes and developer portals.** Editors keep their own index of the open project, and service catalogues record who owns what. Both overlap with this category. We name no vendor here because we verified no claim on their pages for this article.

## Where Celmis sits

Celmis puts the four jobs on one index, on your own machine.

- **Understand.** Questions across repositories, answered with file and line citations, in the web app or from a coding agent over MCP.
- **Review.** Pull-request review on GitHub, GitLab and Bitbucket that names consumers of a changed route or function in the workspace's other repositories.
- **Secure.** A dependency and CVE audit, a CycloneDX SBOM and an evidence pack.
- **Fix.** From an alert or a dependency finding, a person presses Fix from here to open an embedded Claude Code session on the operator's own Anthropic API key. The runner opens a pull request. A person merges it.

The symbol graph is built with tree-sitter and no model. Twenty-four languages parse into it, 1C:Enterprise among them. The model provider is the operator's own and can be a local model server.

It runs under `docker compose` on one machine. There is no hosted edition. The core is AGPL-3.0, free for five people. Above that, Team is $15 per seat a month and Business is $29, billed yearly. See [pricing](/pricing/) and [how the self-hosted price compares](/compare/).

## A worked example: install and check what was read

The whole installation is three commands, from the [guide](/docs/guide/):

```bash
git clone https://github.com/Celmis-labs/Celmis.git celmis && cd celmis
./scripts/init-env.sh              # writes .env and fills every secret
docker compose --env-file .env up -d
```

On a clean server this took 197 seconds from `git clone` to six healthy services. Postgres and Qdrant are bundled.

After a repository is indexed, one command says what the index holds:

```bash
docker compose exec api analyzer graph-stats <repo>
```

It counts the symbols and edges in the graph, by kind. In a review, a changed file in a language without a parser is named, not skipped in silence.

## What it does not do

- It has no cloud version. If you want a vendor to run it for you, Celmis is the wrong choice.
- It does not keep a full cross-repository call graph. Links between repositories come from contracts: HTTP routes served and called, packages published and imported, for Python, TypeScript and JavaScript, Go and Java. Questions and the MCP reference lookup across repositories match names per repository, which is a heuristic. The page on [questions across repositories](/cross-repository-code-search/) explains the boundary.
- It does not watch your services. Your monitoring does that, and Celmis starts from the alert it sends.
- It opens pull requests, and a person merges them. The [Software Factory](/software-factory-issue-to-merged-pr/) merges on its own only at autonomy level L2, if you turn it on. It never deploys.
- It does not claim regulatory compliance on anyone's behalf.
- Its review is not the best on public benchmarks. It placed 17th of 50 on the Martian Code Review Bench offline set, measured before later review changes and not yet re-run.

## FAQ

### Is code intelligence the same as AI code review?

No. Review is one use of a code index. Search, navigation, dependency audit and agent context are others, and a platform serves several of them from the same index.

### Does a code intelligence platform need a language model?

Not to build the index. In Celmis the symbol graph is built by tree-sitter with no model, and the dependency audit is deterministic. A model writes answers and review comments from what the index returns.

### Can it run without sending code to a vendor?

Celmis is self-hosted. Beyond the git host it works with, code goes only to the model provider the operator configures. The dependency audit also asks OSV and the package registries about package names and versions. With a local model server for chat and embeddings, an installation can run without internet access.

### How many repositories can one index hold?

Celmis sets no limit on the number of repositories. One installation runs with 39.

## Sources

Vendor pages as read on 21 December 2026.

- Sourcegraph Code Search: https://sourcegraph.com/code-search
- GitHub code navigation: https://docs.github.com/en/repositories/working-with-files/using-files/navigating-code-on-github
- CodeRabbit: https://www.coderabbit.ai/
- OSV-Scanner: https://google.github.io/osv-scanner/
- CycloneDX: https://cyclonedx.org/
- Model Context Protocol: https://modelcontextprotocol.io/introduction
