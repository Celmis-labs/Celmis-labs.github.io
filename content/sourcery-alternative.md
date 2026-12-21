Sourcery can be self-hosted, but its pricing page puts self-hosting, single sign-on and your own LLM keys on the Enterprise plan, which is sold through a demo and a quote. Celmis is a self-hosted alternative that needs no sales conversation: the core is AGPL-3.0, it runs under `docker compose`, and it is free for five people with your own model keys from the first day. Sourcery remains the better choice if you want security scanning beyond dependencies, review in the editor, or a hosted service.

Statements about Sourcery paraphrase its pricing page and documentation as read on 21 December 2026.

## What Sourcery offers and at what price

Sourcery reviews every pull request and scans repositories for security issues. Its documentation says one scan covers secrets, static analysis, infrastructure as code, dependencies and licences. It runs on GitHub and GitLab, including self-managed GitLab, and on GitHub Enterprise Server for Enterprise customers.

The pricing page lists these plans, per developer a month on annual billing:

- **Team**, $24. 40,000 reviewed lines per developer a month. Pull-request review, security scanning of pull requests, one-click fixes, automatic approval of low-risk pull requests, custom rules, Jira and Linear integrations.
- **Scale**, $48. 80,000 lines. Adds codebase security with nightly scans of 25 repositories and on-demand scans.
- **Max**, $96. 160,000 lines and nightly scans of 100 repositories.
- **Open Source**, free for public repositories, with 10,000 lines a month.
- **Enterprise**, by quote. Self-hosting, SSO, GitHub Enterprise Server, invoice billing, your own LLM keys.

On self-hosting, the documentation says Sourcery can run entirely inside your own infrastructure under an Enterprise agreement, and directs you to sales for the architecture and a quote. Bringing your own LLM is also Enterprise. The page says there is no dashboard setting for it today and Sourcery sets it up on request.

For the hosted plans, the documentation names OpenAI and Anthropic as the model providers. It says neither they nor Sourcery train on your code, and that Sourcery does not retain it.

## The two products in a table

| | Sourcery | Celmis |
|---|---|---|
| Hosted service | Yes, from $24 a developer a month | None |
| Self-hosted edition | Enterprise agreement | Every plan |
| Self-hosted price | Not published | $0 up to 5 people. $15 a seat a month for 6 to 50, $29 for 6 to 200, billed yearly |
| Own model keys | Enterprise, set up by Sourcery on request | Every plan, set in the web interface. Local servers work too |
| Single sign-on | Enterprise | Free for 5 people, everyone on Business |
| Source | Not stated on the pages read | Public repository, AGPL-3.0 core |
| Forges | GitHub, GitLab including self-managed, GitHub Enterprise Server | GitHub, GitLab including self-managed, Bitbucket Cloud |
| Security | Secrets, static analysis, infrastructure as code, dependencies, licences | Dependency and CVE audit with a CycloneDX SBOM |
| Editor | VS Code, Cursor, Windsurf, JetBrains | No editor plugin for review. An MCP server for coding agents |

## If the reason is keeping code on your servers

Teams look for a self-hosted reviewer for three reasons: a policy that code stays on company machines, a wish to choose the model, or a closed network.

Celmis addresses all three in the free edition. The whole stack runs on one machine. The model provider is yours: a cloud provider with your key, or a local OpenAI-compatible server such as Ollama, vLLM or llama.cpp. A paid licence is a signed token verified offline, and there is no telemetry.

Sourcery addresses the first two on Enterprise. Whether a fully closed network is supported is a question for its sales team. The pages we read do not say.

## What Celmis does with an index

Celmis parses all connected repositories into a symbol graph with tree-sitter and no model. Review reads it to see beyond the changed repository. It records which HTTP routes each repository serves and calls, and which packages it publishes and imports, in Python, TypeScript and JavaScript, Go and Java. When a merge request changes a route, the review lists the consumers in other repositories with file and line. Celmis does not hold a graph of every function call between repositories.

The index also answers questions across repositories with citations and serves coding agents through an [MCP endpoint](/mcp/). A dependency finding can become a fix pull request, which Celmis opens and never merges.

## Approval

Both products can approve. Sourcery's Team plan lists automatic approval of low-risk pull requests. Celmis approves only when a repository turns on `approve_when_clean`, and only when nothing reaches the repository's comment level.

## Where Sourcery is the better choice

- **You need broad security scanning.** Sourcery lists secrets, static analysis, infrastructure as code and licence checks. Celmis audits dependencies and produces an SBOM. It is not a static analysis scanner.
- **You maintain open source.** Sourcery is free on public repositories.
- **You want suggestions in the editor.** Sourcery has editor integrations. Celmis has no code completion and no IDE autocomplete.
- **You want nothing to operate.** Sourcery's cloud plans work with a self-managed GitLab without a server of your own.

## The benchmark

On the Martian Code Review Bench offline set Celmis is 17th of 50. Our front page calls that not flattering. We quote no result for Sourcery. Try both on your own pull requests.

## When Celmis is the wrong choice

- Your code may go to a hosted service. Sourcery's cloud plans are then less work.
- You need static analysis and secret scanning from the same tool.
- You have no one to run a Docker host.
- You need more than 200 seats under a standard price list, or a support contract.

## Cost

Fifteen people on Celmis Team pay $2,700 a year and their own model bill. The [pricing page](/pricing/) lists the plans. The [comparison page](/compare/) shows which vendors publish a self-hosted price. For a GitLab-specific view, see [the GitLab Duo comparison](/gitlab-duo-alternative/).

## Try it

Celmis installs with one clone, one script that writes the settings, and one `docker compose` command on a machine with Docker and about 4 GB of free RAM. The [guide](/docs/guide/) covers the steps.

## Sources

Read on 21 December 2026.

- Sourcery pricing: https://www.sourcery.ai/pricing
- Sourcery documentation: https://docs.sourcery.ai/
- Self-hosted Sourcery: https://docs.sourcery.ai/trust/self-hosted-sourcery/
- Bring your own LLM: https://docs.sourcery.ai/trust/bring-your-own-llm/
- LLM providers and data handling: https://docs.sourcery.ai/trust/llm-providers/
- Celmis source and benchmark results: https://github.com/Celmis-labs/Celmis
