Greptile offers self-hosting on its Enterprise plan, under a licence obtained from its sales team, at a price it does not publish. Celmis is an open-source alternative that is self-hosted by design: the core is AGPL-3.0, the source is public, and an installation is free for up to five people. Both build an index of the code before they review it. They differ in who can run them without a sales call, and in what the index is used for besides review.

The statements about Greptile here paraphrase its own pricing page and documentation as read on 21 December 2026.

## How Greptile is offered

Greptile describes itself as an AI code review agent that reviews every pull request and builds a graph of the whole repository to judge how a change affects the rest of the system. It learns from reactions and replies, and its documentation says it comments less over time on what a team ignores.

Its pricing page has three plans:

- **Starter** is free for one active developer, with 50 credits a month.
- **Pro** is $1 a credit with no seat fees. A base review costs 1 credit, a Plus review 3 and an Apex review 10.
- **Enterprise** is priced per organisation. It adds self-hosting, SSO and SAML, and role-based access control.

The self-hosting documentation describes two deployments. Docker Compose on a single Linux VM is meant for up to 100 developers. Kubernetes with Helm charts is meant for more. Both need a licence, requested from sales, and credentials for Greptile's container registry. The operator configures three models, a reasoning model, a fast model and an embeddings model, from OpenAI, Anthropic, AWS Bedrock, Azure OpenAI or GCP Vertex AI.

## Greptile and Celmis compared

| | Greptile | Celmis |
|---|---|---|
| Hosted service | Yes. Free for one developer, then $1 a credit | None |
| Self-hosted edition | Enterprise plan. Licence and registry access from sales | Every plan. Clone the public repository and run `docker compose` |
| Self-hosted price | Not published | $0 up to 5 people, then $15 or $29 a seat a month, billed yearly |
| Licence | Commercial licence for self-hosting | AGPL-3.0 core. Licensed features are readable in the same repository |
| Forges | GitHub, GitLab, Bitbucket, Gitea. Perforce on premises | GitHub, GitLab, Bitbucket |
| Models when self-hosted | OpenAI, Anthropic, AWS Bedrock, Azure OpenAI, GCP Vertex AI | Gemini, Anthropic, OpenAI, OpenRouter, Groq, Mistral, or a local server |
| Scope | Pull-request review, with a knowledge base served over MCP | Review, questions across repositories, dependency audit, fix pull requests, MCP server |
| Sizing the vendor publishes | 4 cores and 16 GB RAM for 5 to 10 developers | About 4 GB of free RAM on one machine |

## The index, and what else reads it

Celmis builds its symbol graph without a model, mostly with tree-sitter, across 24 languages. Pull-request review is one use of it. The same index answers questions that span repositories, with file and line citations. It feeds a dependency and CVE audit that produces a CycloneDX SBOM. It serves coding agents over [MCP](/mcp/): 64 tools on one endpoint, 47 of them read-only, under the same access rules as the web interface.

Links between repositories come from contracts. Celmis records the HTTP routes a repository serves and calls, and the packages it publishes and imports, in Python, TypeScript and JavaScript, Go and Java. A pull request that removes a route or makes a parameter required gets a review that names the consumers in the other repositories. Elsewhere, cross-repository lookups are matched by name and labelled as heuristic. Celmis does not claim a resolved graph of every call between repositories.

## Local models and closed networks

Greptile's documentation says self-hosting is for teams that need data sovereignty, air-gapped environments or custom model providers. The same page lists outbound HTTPS to the model and forge providers as a requirement, and the providers it names are cloud services. If you need a fully closed network, ask Greptile how that is arranged.

Celmis documents the closed case directly. Chat, review, the agent and embeddings can all point at a local model server, Ollama, vLLM or llama.cpp. A licence is a signed token checked offline at start-up. There is no telemetry.

## Where Greptile is the better choice

- **You do not want to run anything.** Greptile has a hosted service with a 14-day trial. Celmis has no cloud edition at all.
- **Your code is on Gitea or Perforce.** Greptile lists both. Celmis does not.
- **You have more than 100 developers and want Kubernetes.** Greptile documents Helm charts and horizontal scaling. Celmis runs on one machine under `docker compose`.
- **You want a vendor relationship.** Greptile's Enterprise plan includes a dedicated support channel and custom terms. Celmis support is best effort by email on Team and Business.
- **You use AWS Bedrock, Azure OpenAI or Vertex AI.** Greptile names them. Celmis's requirements name other providers.

On the Martian Code Review Bench offline set, Celmis is 17th of 50, a position our own site calls not flattering. Martian's published evaluations hold several Greptile rows, so you can compare them yourself. Review quality on that set is no reason to pick Celmis over Greptile.

## When Celmis is the wrong choice

- A hosted product is acceptable. It will be less work.
- You want a learning reviewer and nothing else. Celmis also learns from dismissed findings and `remember` rules, but it comes with an index, an audit and an MCP server that you would have to run regardless.
- You need a single installation for several hundred engineers with high availability.
- You need contractual support.

## What a licence costs

Up to five people pay nothing. Thirty people on the Team plan pay $5,400 a year, and model usage goes to your own provider. See [pricing](/pricing/) for the plans and [the comparison](/compare/) for other vendors' published figures.

## Try it

The [guide](/docs/guide/) starts with the install: one clone, one script that writes the environment file, one `docker compose` command. A free Gemini key is enough to evaluate it.

## Sources

Read on 21 December 2026.

- Greptile pricing: https://www.greptile.com/pricing
- Greptile introduction: https://www.greptile.com/docs/introduction
- Greptile self-hosting deployment options: https://www.greptile.com/docs/self-hosting/deployment-options
- Martian Code Review Bench, offline results: https://github.com/withmartian/code-review-benchmark
- Celmis source: https://github.com/Celmis-labs/Celmis
