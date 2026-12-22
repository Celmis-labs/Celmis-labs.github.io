CodeAnt AI is a hosted service that reviews pull requests and scans code, dependencies, clouds and running applications. Celmis is self-hosted and open source: it runs under Docker on your own machine, and your code does not leave it unless you send it to a model provider you chose. CodeAnt covers far more of security. Celmis covers less of it and adds an index of all your repositories that review, questions, the dependency audit and coding agents share.

What follows about CodeAnt is paraphrased from its pricing page and documentation as read on 23 December 2026. Links are at the end.

## What CodeAnt publishes

The pricing page lists a free plan and paid modules priced per developer.

- **Free** is for teams of up to 10 developers. It covers 10 private repositories up to 250,000 lines, with monthly allowances for AI reviews and for pull requests that fix CVEs. No card is needed.
- **AI Code Review** is $30 a developer a month, or $24 billed yearly.
- **Code Quality** and **Code Security** are separate modules. Code Security covers static analysis, secrets, infrastructure as code, dependency scanning and an SBOM. Review and security together are $40 a developer a month.
- Cloud security, DAST and API fuzzing, attack-surface monitoring and pentests are priced per account, application or domain. **Enterprise** is priced on an annual contract.

The documentation sets CodeAnt up against GitHub, GitLab, Bitbucket and Azure DevOps, including GitHub Enterprise Server, self-managed GitLab, Bitbucket Data Center and Azure DevOps Server. In those setups CodeAnt's hosted service connects to your forge, and the GitHub Enterprise page lists a CodeAnt IP address to allow through your firewall.

CodeAnt also has a CLI, IDE extensions and an MCP server that gives coding agents its scan results, findings and pull requests.

We found no documentation page about running CodeAnt itself on your own servers, and no published price for doing so. CodeAnt's blog mentions deployment in your own cloud or on premises. Ask CodeAnt what that involves before you count on it.

## CodeAnt and Celmis in one table

| | CodeAnt AI | Celmis |
|---|---|---|
| Where it runs | CodeAnt's hosted service. Own-cloud deployment mentioned on the blog only | Your machine, under Docker Compose |
| Licence | Commercial | AGPL-3.0 core, with paid features under their own terms in the same repository |
| Free edition | Up to 10 developers, with monthly limits | Up to 5 people, self-hosted |
| Review price | $24 a developer a month billed yearly | $15 a seat a month for 6 to 50 seats, $29 for 6 to 200, billed yearly. Model costs are yours |
| Forges | GitHub, GitLab, Bitbucket, Azure DevOps, cloud and self-managed | GitHub, GitLab, Bitbucket Cloud |
| Security scanning | Static analysis, secrets, IaC, dependencies, containers, cloud, DAST, pentests | Dependency and CVE audit with a CycloneDX SBOM, and checks for malicious packages |
| Questions about the code | Not described in the documentation | Questions across repositories with file and line citations |
| MCP for coding agents | Scan results, findings and pull requests | 64 tools over the code index: symbols, files, questions, review and audit |
| Models | Not named in the documentation | Your keys, or a local OpenAI-compatible server such as Ollama |

## Where the two differ in shape

CodeAnt is a security and quality platform, and review is one module of it. Its documentation describes the context for a review as a call graph of the repository being reviewed.

Celmis is built around one index. It parses every connected repository once with tree-sitter, without a model, and stores a symbol graph. The index also records contracts between repositories: the HTTP routes each one serves and calls, and the packages it publishes and imports, for Python, TypeScript, JavaScript, Go and Java. A pull request that removes a route gets a review that names the consuming repositories with file and line. These links come from contracts and are used in review. They are not a graph of every function call.

## Where CodeAnt is the better choice

- **You want one vendor for application security.** Static analysis, secrets, IaC, containers, cloud posture and DAST are all on CodeAnt's price list. Celmis audits dependencies and nothing else on that list.
- **You use Azure DevOps or a self-managed GitHub or Bitbucket.** CodeAnt documents all of them. Celmis supports GitHub, GitLab and Bitbucket Cloud.
- **Your team is six to ten people and wants a free hosted plan.** CodeAnt's free plan goes to ten developers.
- **You do not want to run a server.** CodeAnt is hosted. Celmis has no cloud edition.

## Where Celmis is the better choice

- **Code may not leave your network.** Celmis runs on your machine and works with a local model. CodeAnt's documented setup sends code to its hosted service.
- **You want to read and change the source.** Celmis is AGPL-3.0. CodeAnt is commercial.
- **Your services span many repositories.** Celmis reviews against the routes and packages other repositories use, and answers questions across all of them.
- **You want a coding agent to read your code through the index.** The Celmis MCP server gives agents symbols, files and answers with citations.

## What the benchmark says about Celmis

Celmis is 17th of 50 on the Martian Code Review Bench offline set. Our own site calls that position not flattering. We publish no figure for CodeAnt here. Run both on one of your own pull requests before choosing.

## Related pages

The [list of self-hosted AI code review tools](/self-hosted-ai-code-review-tools/) covers twelve reviewers that can run on your servers. The [dependency audit page](/self-hosted-sbom-dependency-audit/) describes what the Celmis audit checks and exports. Plans are on the [pricing page](/pricing/).

## Try it

Celmis needs Docker with Compose v2 and about 4 GB of free RAM. The [guide](/docs/guide/) walks through the install and the forge connection. `analyzer review` posts nothing unless you add `--post`.

## Sources

Read on 23 December 2026.

- CodeAnt pricing: https://www.codeant.ai/pricing
- CodeAnt documentation index: https://docs.codeant.ai/llms.txt
- CodeAnt GitHub Enterprise setup: https://docs.codeant.ai/setup/github_enterprise.md
- CodeAnt MCP server: https://docs.codeant.ai/cli/mcp-server.md
- CodeAnt review context: https://docs.codeant.ai/blog/superhuman-context.md
- CodeAnt blog on deployment: https://codeant.ai/blogs/ai-code-review-security-checklist
- Celmis source and benchmark results: https://github.com/Celmis-labs/Celmis
