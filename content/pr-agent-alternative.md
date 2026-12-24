PR-Agent is still free, MIT-licensed and self-hostable, but it is no longer Qodo's product: its README calls it a community-maintained legacy project that Qodo donated. Qodo Merge, its commercial sibling, has been folded into Qodo, where on-premises deployment is an Enterprise feature. Celmis is a self-hosted alternative for teams that want more than a stateless reviewer: an index of all their repositories that review, questions, a dependency audit and coding agents share.

The statements about PR-Agent and Qodo are paraphrased from the project's repository and Qodo's pricing page as read on 21 December 2026.

## Where PR-Agent and Qodo Merge stand

The repository now lives at `The-PR-Agent/pr-agent` on GitHub, and the old `qodo-ai/pr-agent` address redirects there. The README says Qodo has donated the project to the open-source community, that it is fully community-owned, and that it is distinct from Qodo's main code review product. It also says Qodo Merge, the former enterprise version, was rebranded and evolved into Qodo.

The project is active. The latest release is v0.51.0, published on 30 November 2026. It supports GitHub, GitLab, Bitbucket, Azure DevOps and Gitea. It runs as a CLI, a GitHub Action, a Docker image or behind webhooks, and it reaches models through LiteLLM. The commands shown are `/describe`, `/review` and `/ask`. The README notes that `/improve` was folded into `/review` after v0.50.0.

Qodo's pricing page has a 14-day trial and no permanent free tier. Pro Team is $30 a month for 2,000 pooled credits, with no seat price, and the page puts an average review at about $1.55. Enterprise is priced on request and is the only plan with on-premises or air-gapped deployment, single-tenant hosting and your own model keys.

## Three options in one table

| | PR-Agent | Qodo | Celmis |
|---|---|---|---|
| Who maintains it | Community | Qodo | Celmis Labs |
| Licence | MIT | Sold as paid plans | AGPL-3.0 core |
| Self-hosted | Yes. CLI, GitHub Action, Docker, webhooks | Enterprise plan only | Yes, the only mode. `docker compose` |
| Price to self-host | $0 | Not published | $0 up to 5 people, then $15 or $29 a seat a month, billed yearly |
| Forges | GitHub, GitLab, Bitbucket, Azure DevOps, Gitea | GitHub, GitLab, Bitbucket, Azure DevOps. Gerrit on Enterprise | GitHub, GitLab, Bitbucket |
| Models | Any model reachable through LiteLLM | Vendor's. Your own keys on Enterprise | Your own provider and key, or a local server |
| Keeps an index of your code | Not described in the README | Context Engine and a cross-repository map on Pro Team | Yes. One symbol graph over all repositories |
| Besides PR review | PR descriptions and questions about a PR | Pre-PR review skills, rules, analytics | Questions across repositories, dependency audit and SBOM, fix pull requests, MCP server |

## What changes when there is an index

PR-Agent starts from a pull request each time. It can be a single step in a CI job with nothing kept between runs. That is its strength: no server, no database, no state.

Celmis is the opposite trade. It runs six services, with Postgres and Qdrant bundled, and it reads your repositories once into a symbol graph built with tree-sitter. That costs a machine and upkeep. It buys the following.

- **Review that looks outside the diff.** Celmis records the HTTP routes each repository serves and calls and the packages it publishes and imports, for Python, TypeScript and JavaScript, Go and Java. When a pull request removes a route or a function, or changes a route's method or path, the review names the consumers in other repositories with file and line. This is built from contracts and is not a graph of every function call.
- **Questions with citations** across repositories, outside any pull request.
- **A dependency and CVE audit** that runs without a model and produces a CycloneDX SBOM.
- **An [MCP endpoint](/mcp/)** that lets Claude Code, Cursor or Codex read the same index.
- **Access control and an audit trail** per repository.

The reviewer also keeps memory between pull requests: `remember` rules, learning from findings a team dismisses, and incremental review of each push. A review approves only when the repository turns on `approve_when_clean`, and review never merges. Only the [Software Factory](/software-factory-issue-to-merged-pr/), at autonomy level L2 and if you turn it on, merges its own pull requests.

## Where PR-Agent or Qodo is the better choice

- **You want review in CI with no server.** PR-Agent as a GitHub Action is a workflow file and a model key. Nothing in Celmis is that light.
- **You have more than five people and no budget.** PR-Agent has no seat limit. The free Celmis build admits five people.
- **You prefer a permissive licence.** MIT lets you embed and modify PR-Agent with few conditions. The AGPL asks more of anyone who offers a modified Celmis over a network.
- **You use Azure DevOps or Gitea.** PR-Agent supports both. Celmis does not.
- **You want a hosted product or the stronger benchmark result.** Qodo is a cloud service. Martian's published offline evaluations include several Qodo rows. Our own run, added to Martian's 49 published rows, puts Celmis 17th of 50, which our site calls not flattering. PR-Agent has no row of its own in that set.

## When Celmis is the wrong choice

- All you need is a comment on each pull request. PR-Agent does that for free with far less to operate.
- You cannot dedicate a machine with Docker and about 4 GB of free RAM.
- You want a vendor-run cloud service. Celmis has no hosted edition.
- You need Azure DevOps, Gitea or Gerrit.
- You need a support contract with response times.

## Cost

PR-Agent costs nothing but model usage. Celmis costs nothing for five people. A team of ten pays $1,800 a year on the Team plan, and model usage goes to its own provider in both cases. The [pricing page](/pricing/) has the plans, and the [comparison page](/compare/) sets PR-Agent, Qodo and Celmis next to other self-hosted products.

## Try it

If you run PR-Agent today, you can keep it while you evaluate. Install Celmis from the [guide](/docs/guide/), index two repositories that call each other, and compare the two reviews on the same pull request.

## Sources

Read on 21 December 2026.

- PR-Agent repository and README: https://github.com/The-PR-Agent/pr-agent
- PR-Agent releases: https://github.com/The-PR-Agent/pr-agent/releases
- Qodo pricing: https://www.qodo.ai/pricing/
- Martian Code Review Bench, offline results: https://github.com/withmartian/code-review-benchmark
- Celmis source: https://github.com/Celmis-labs/Celmis
