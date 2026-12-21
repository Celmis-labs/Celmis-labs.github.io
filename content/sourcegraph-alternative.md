Sourcegraph is no longer developed in the open, and its only published plan is Enterprise, starting at $16,000 a year. Celmis is an open-source, self-hosted tool that overlaps with part of it: one index of all your repositories, with search, symbol lookup and cited answers across them. It is not a replacement for Sourcegraph's code search on a very large codebase, and this page says where the line falls.

What follows about Sourcegraph is paraphrased from its pricing page, documentation and public repository as read on 21 December 2026.

## What changed at Sourcegraph

The repository `sourcegraph/sourcegraph-public-snapshot` on GitHub was archived on 30 September 2024. Its README says Sourcegraph moved to a private monorepo and that the snapshot is a copy from just before the move. It also says the repository holds primarily non-OSS-licensed files and points to the last commit made under the Apache licence.

The pricing page lists one plan, Enterprise, starting at $16K as a minimum annual contract that scales with team size. It includes code search and navigation, Deep Search, Batch Changes, Insights and monitoring, an MCP server, API and CLI. Deployment is single-tenant cloud or self-hosted. The self-hosting documentation lists Docker Compose, Kubernetes and a single-node deployment, on Enterprise plans.

## Sourcegraph and Celmis compared

| | Sourcegraph | Celmis |
|---|---|---|
| Main job | Code search and navigation across an organisation's code | One index for questions, review, dependency audit and fixes |
| Source | Private monorepo. The public snapshot is archived | Public repository, AGPL-3.0 core |
| Entry price | From $16,000 a year, minimum annual contract | $0 for up to 5 people. Team from $1,080 a year |
| Self-hosted | Yes, on Enterprise. Docker Compose, Kubernetes or single node | Yes, the only way it runs. `docker compose` on one machine |
| Hosted | Single-tenant cloud | None |
| Code hosts | GitHub, GitLab, Bitbucket Cloud and Server, Azure DevOps, Gerrit, AWS CodeCommit, other Git hosts, Perforce, Plastic SCM | GitHub, GitLab, Bitbucket |
| Cross-repository references | Precise navigation by symbol identity from uploaded SCIP indexes | Contracts (HTTP routes and packages) used in review. Other lookups match by name |
| Large-scale changes | Batch Changes | No equivalent. Fixes are single pull requests |
| MCP for coding agents | Yes | Yes, 64 tools on one endpoint |

## What Celmis covers

Celmis reads a team's repositories once and keeps a symbol graph of them, built with tree-sitter and no model, in 24 languages. On top of that index:

- **Search and reading.** `find` ranks symbols, `outline` shows a file, `read_symbol` returns one body, `refs` lists callers and `grep` finds literals and config keys. `grep` covers every readable repository, 41 per call with a cursor. `find` searches up to 41 per call and says when it cut.
- **Questions.** An answer spans repositories and carries file and line citations.
- **Pull-request review** on GitHub, GitLab and Bitbucket, which names the consumers in other repositories when a route or a function they depend on is removed or changed.
- **Dependency audit** with a CycloneDX SBOM.
- **The same index over [MCP](/mcp/)**, so an agent in Claude Code, Cursor or Codex reads it under the same access rules.

## What Celmis does not cover

This is the part to read before you replace anything.

Sourcegraph's precise code navigation connects definitions and references by symbol identity. It can tell two methods with the same name apart, and it follows indexed dependencies across repositories when the indexes carry compatible package identities and versions. Celmis does not do that across repositories. Its `refs` and `find_consumers` tools match by name outside the repository, and `refs` labels its result as heuristic. Its strong cross-repository links come from contracts only: HTTP routes served and called, packages published and imported, in Python, TypeScript and JavaScript, Go and Java. Those links are used in review.

Celmis has nothing like Batch Changes. It can open a fix as a pull request from an alert or a dependency finding, one at a time, and a person merges it. It does not run a change across hundreds of repositories and track it.

Celmis has no code insights dashboards and no code monitoring.

Celmis runs on one machine. One installation is documented as running with 39 repositories. Nothing in its documentation speaks to thousands.

## Where Sourcegraph is the better choice

- **Search is the job.** If engineers spend their day in code search across a large estate, Sourcegraph is built for that. Celmis is not a search engine first.
- **You need exact references.** Go to definition and find references by symbol identity, across repositories, need SCIP indexes. Celmis offers name matching there.
- **You run changes across many repositories.** Batch Changes exists for it.
- **Your code is in Gerrit, Azure DevOps, Perforce or Plastic SCM.** Sourcegraph lists them. Celmis does not.
- **You want a managed single-tenant cloud.** Celmis has no hosted edition.
- **You want a vendor and an enterprise contract.** Celmis support is best effort by email.

## When Celmis is the wrong choice

- You have a large monorepo or thousands of repositories and need fast search over all of them.
- You need compiler-accurate cross-repository navigation.
- You need a hosted service.
- Your budget and scale already justify a $16,000 minimum, and search is what you are buying.

Celmis fits a different case: a small team that owns several services, must keep the code on its own servers, and wants questions, review and a dependency audit over one index instead of a search product alone. On review quality its public record is modest: 17th of 50 on the Martian Code Review Bench offline set, which our site calls not flattering. Sourcegraph has no row in that set.

## Price

The free edition admits five people. Above that, Team is $15 a seat a month for 6 to 50 seats and Business is $29 for 6 to 200, billed yearly, with model usage paid to your own provider. The numbers are on the [pricing page](/pricing/), and the [comparison page](/compare/) lists Sourcegraph's minimum next to other vendors.

## Try it

The [guide](/docs/guide/) covers the install and the first indexed repository. On a clean server the measured time from `git clone` to six healthy services was 197 seconds.

## Sources

Read on 21 December 2026.

- Sourcegraph pricing: https://sourcegraph.com/pricing
- Sourcegraph self-hosted documentation: https://sourcegraph.com/docs/self-hosted
- Sourcegraph code hosts: https://sourcegraph.com/docs/admin/code_hosts
- Sourcegraph precise code navigation: https://sourcegraph.com/docs/code-search/code-navigation/precise_code_navigation
- Sourcegraph public snapshot repository: https://github.com/sourcegraph/sourcegraph-public-snapshot
- Celmis source: https://github.com/Celmis-labs/Celmis
