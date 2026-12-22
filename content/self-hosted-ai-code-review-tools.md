Twelve products offered a self-hosted way to run AI code review when we read their own pages on 21 December 2026. Four are open source and free to run: PR-Agent, Kodus Community, ReviewPhin and Codra. Celmis is free for five people, LiveReview says self-hosting starts free, Bito publishes an add-on price, and the rest sell self-hosting through an enterprise plan. This page lists each one with its price, licence and forges, and does not rank them.

We build Celmis, so it is one entry here. Every other entry is paraphrased from the vendor's own pricing page, documentation or README, linked at the bottom. Graphite and GitHub Copilot code review are absent because neither has a self-hosted edition. CodeAnt AI is absent because its documentation describes only its hosted service. See [the CodeAnt comparison](/codeant-alternative/).

## The table

| Product | Self-hosted price | Licence | Forges | Beyond review |
|---|---|---|---|---|
| Celmis | $0 to 5 people, then $15 or $29 a seat a month | AGPL-3.0 core | GitHub, GitLab, Bitbucket Cloud | Code questions, dependency audit, MCP |
| Kodus | Community $0. Enterprise by quote | AGPL-3.0 plus enterprise licence | GitHub, GitLab, Bitbucket, Azure DevOps, Forgejo | Rules, issue tracking, CLI |
| PR-Agent | $0 | MIT | GitHub, GitLab, Bitbucket, Azure DevOps, Gitea | Describe and ask commands |
| ReviewPhin | No price listed | MPL 2.0 | GitLab, GitHub | Project memory |
| Codra | No price listed | AGPL-3.0 | GitHub | Dashboard, model routing |
| LiveReview | Starts free. Paid tiers by lines of code | Modified Sustainable Use License | GitHub, GitLab, Bitbucket, Gitea, Azure DevOps | Commit-time CLI, CI gates |
| Bito | Professional plus $5 a seat a month | Commercial | GitHub, GitLab, Bitbucket | IDE review |
| CodeRabbit | Enterprise, 500 seats or more | Commercial | GitHub, GitLab, Bitbucket, Azure DevOps | Separately billed add-ons |
| Greptile | Licence from sales | Commercial | GitHub, GitLab, Perforce | Not covered here |
| Qodo | Enterprise, by quote | Commercial | GitHub, GitLab, Bitbucket, Azure DevOps | Rules system, analytics |
| Sourcery | Enterprise, by quote | Commercial | GitHub, GitLab | Security scanning |
| GitLab Duo Self-Hosted | Add-on to Premium or Ultimate | Commercial | GitLab Self-Managed | Other Duo features |

"Commercial" means the pages we read name no open-source licence for the self-hosted edition. Model usage is extra in every row where you bring your own keys.

## Open source and free to run

**PR-Agent.** MIT licence. The README calls it a community-maintained legacy project of Qodo, donated to the community and on its way to a foundation. It runs as a CLI, a GitHub Action, in Docker or behind webhooks, on GitHub, GitLab, Bitbucket, Azure DevOps and Gitea. Models go through LiteLLM, and Ollama is named. Besides review it has commands to describe a pull request and to ask questions about it. More in [our PR-Agent comparison](/pr-agent-alternative/).

**Kodus.** AGPL-3.0, with files marked `ee` under a separate enterprise licence. Community is free to self-host with unlimited users, up to 10 rules and up to 3 plugins. Enterprise adds single sign-on, roles and audit logs at a price from sales. It runs with Docker and needs at least 2 CPU cores and 8 GB of RAM. It supports GitHub, GitLab, Bitbucket, Azure DevOps and Forgejo, and accepts any OpenAI-compatible endpoint. See [the Kodus comparison](/kodus-alternative/).

**ReviewPhin.** MPL 2.0. Its Docker Hub page describes self-hosted review for GitLab and GitHub, deployed with Docker Compose or a Helm chart. It drives an agent harness, currently GitHub Copilot CLI, and can use an OpenAI-compatible API. It re-reviews incrementally and keeps project memory. No price is listed.

**Codra.** AGPL-3.0, and described as beta. It reviews GitHub pull requests only and runs on Docker, Node.js or Cloudflare Workers. A dashboard holds job history, per-repository rules and model routing across several providers. No price is listed.

## Free to start, with a commercial licence above

**Celmis.** AGPL-3.0 core, with paid features under separate terms in the same repository. Free for five people. Team is $15 a seat a month for 6 to 50 seats and Business is $29 for 6 to 200, billed yearly. It runs under `docker compose` and has no hosted edition. Forges are GitHub, GitLab and Bitbucket Cloud. The model is the operator's own provider or a local OpenAI-compatible server. Beyond review it answers questions across repositories, audits dependencies with an SBOM, opens fix pull requests that it never merges, and serves an [MCP endpoint](/mcp/). In review it links repositories through route and package contracts for four language families, not through every function call. It is 17th of 50 on the Martian Code Review Bench offline set, which our own site calls not flattering. Plans are on [the pricing page](/pricing/).

**LiveReview.** The README states a modified Sustainable Use License: source available, internal use and modification allowed, resale not. It says self-hosting starts free. Paid tiers are priced by lines of code, and the Enterprise tier lists SSO. It supports GitHub, GitLab, Bitbucket, Gitea and Azure DevOps, and accepts your own keys, including a self-hosted Ollama model. It adds commit-time review from a CLI and merge gates in CI.

## Self-hosting with a published add-on price

**Bito.** The Professional plan shows $20 and $25 a seat a month, and self-hosting is a $5 a seat a month add-on. The plan includes 5,000 reviewed lines per seat a month. The self-hosted agent is a Docker image, and its prerequisites list a Bito Access Key as required. Platforms are GitHub, GitLab and Bitbucket. Bito also reviews in the IDE. See [the Bito comparison](/bito-alternative/).

## Self-hosting through an enterprise plan

**CodeRabbit.** Its documentation limits self-hosting to Enterprise customers with 500 or more seats. It ships as a container image with a bring-your-own-model option. No price is published. [Comparison](/coderabbit-alternative/).

**Greptile.** Self-hosting requires a licence from sales. Docker Compose is documented for up to 100 developers and Kubernetes above that. The self-hosting page lists GitHub, GitLab and Perforce, and five cloud model providers. [Comparison](/greptile-alternative/).

**Qodo.** The pricing page puts on-premises and air-gapped deployment, and your own LLM keys, on the Enterprise plan. Platforms are GitHub, GitLab, Bitbucket and Azure DevOps, with Gerrit on Enterprise.

**Sourcery.** Self-hosting, SSO and your own LLM keys are Enterprise, by quote. It runs on GitHub and GitLab and adds security scanning for secrets, static analysis and dependencies. [Comparison](/sourcery-alternative/).

**GitLab Duo Self-Hosted.** For GitLab Self-Managed on Premium or Ultimate with a Duo add-on. You run your own AI gateway and models on platforms such as vLLM, AWS Bedrock or Azure OpenAI. The documentation lists Code Review as generally available from GitLab 18.3. [Comparison](/gitlab-duo-alternative/).

## Related, but not a reviewer

Sourcegraph Enterprise can be self-hosted, from a $16,000 minimum annual contract. Its pricing page describes code search and AI-assisted search and does not mention a review agent. See [the Sourcegraph comparison](/sourcegraph-alternative/).

Tabby, the self-hosted coding assistant, indexed repositories as context for completion and chat, and its documentation describes no pull-request review. Its GitHub repository was archived when we checked on 23 December 2026. See [the Tabby comparison](/tabby-alternative/).

## How to choose

- Start from your forge. Azure DevOps, Gitea, Forgejo and Perforce each narrow the table quickly.
- Decide whether you need review only. PR-Agent, ReviewPhin and Codra do that and little else, which keeps them small.
- Check what the free tier limits: people, rules or lines of code.
- Ask whether the self-hosted edition still needs a key or a licence check from the vendor.
- Read the licence. AGPL, MPL, MIT and source-available terms allow different things.
- Run two candidates on the same real pull request. We publish no scores for other products here.

Costs at 10, 30 and 100 developers are on [the comparison page](/compare/). The checks behind this list are in [self-hosted AI code review](/self-hosted-ai-code-review/), and step-by-step articles are under [guides](/guides/).

## Try it

To try the Celmis entry, follow [the guide](/docs/guide/): one clone, one script that writes the environment file, one `docker compose` command, about 4 GB of free RAM.

## Sources

Vendor pages as read on 21 December 2026, CodeAnt and Tabby on 23 December.

- Kodus: https://kodus.io/en/pricing/ and https://github.com/kodustech/kodus-ai
- PR-Agent: https://github.com/The-PR-Agent/pr-agent
- ReviewPhin: https://hub.docker.com/r/cdwv/reviewphin
- Codra: https://github.com/devarshishimpi/codra
- LiveReview: https://github.com/HexmosTech/LiveReview
- Bito: https://bito.ai/pricing/ and https://docs.bito.ai/ai-code-reviews-in-git/install-run-as-a-self-hosted-service/prerequisites
- CodeRabbit: https://www.coderabbit.ai/pricing and https://docs.coderabbit.ai/self-hosted/github
- Greptile: https://www.greptile.com/docs/self-hosting/overview
- Qodo: https://www.qodo.ai/pricing/
- Sourcery: https://www.sourcery.ai/pricing, https://www.sourcery.ai/security and https://docs.sourcery.ai/trust/self-hosted-sourcery/
- GitLab Duo Self-Hosted: https://docs.gitlab.com/administration/gitlab_duo_self_hosted/
- Sourcegraph: https://sourcegraph.com/pricing
- CodeAnt AI: https://www.codeant.ai/pricing and https://docs.codeant.ai/llms.txt
- Tabby: https://github.com/TabbyML/tabby
- Graphite: https://graphite.com/docs/github-enterprise-server
- GitHub Copilot: https://docs.github.com/en/copilot/get-started/plans
- Celmis: https://github.com/Celmis-labs/Celmis
