Bito sells a self-hosted option for its code review agent as a $5 a seat add-on to the Professional plan, and its documentation lists a Bito access key among the requirements. Celmis is a self-hosted alternative with a public AGPL-3.0 core, your own model provider and no key from a vendor service. It is free for five people. Bito is the better fit if you want review inside the IDE or a hosted service with a stated support response time.

The description of Bito below paraphrases its pricing page and documentation as read on 21 December 2026. The sources are listed at the bottom.

## Bito's plans and its self-hosted agent

The pricing page shows three plans for AI code reviews.

- **Team** shows $12 and $15 a seat a month next to a monthly and annual switch.
- **Professional** shows $20 and $25 a seat a month. It is described as Bito hosted or self-hosted, with self-hosting as a $5 a seat a month add-on. It adds custom review guidelines, Jira, Confluence and Google Docs integrations, and reviews in CI/CD pipelines.
- **Enterprise** is priced by sales. It lists hosted, self-hosted and on-premises deployment, SSO and SAML, custom usage limits, and cross-repository impact analysis powered by a separate product, AI Architect.

Team and Professional include 5,000 reviewed lines per seat a month, then $5 per 1,000 lines. The page names GitHub, GitLab and Bitbucket as Git platforms, and VS Code, JetBrains IDEs, Cursor and Windsurf as editors.

The documentation describes the self-hosted agent as a Docker image that runs as a CLI or as a webhooks service. The prerequisites are a machine with 4 CPU cores, 8 GB of RAM and 80 GB of disk, Docker, a Git provider token and a Bito Access Key, which is marked as required. The webhooks page lists two values for the provider setting, GitHub and GitLab.

The pages we read do not say where the model calls go, and they do not list the customer's own model keys for the review agent. Ask Bito about that before you assume the code stays inside your network.

## Comparison

| | Bito | Celmis |
|---|---|---|
| Hosted service | Yes | None |
| Self-hosting | $5 a seat add-on to Professional, or Enterprise | Every plan, including the free one |
| Self-hosted price for 10 people a year | $3,000 to $3,600: seats times the two published prices plus the add-on, times twelve | $0 for 5 people. $1,800 on Team for 10 |
| Usage limit | 5,000 reviewed lines per seat a month, then $5 per 1,000 | No line limit. You pay your model provider |
| Vendor key needed to run | Bito Access Key is required | No. A paid licence is a signed token checked offline |
| Model | Not stated for the review agent on the pages read | Your provider and key, or a local OpenAI-compatible server |
| Source | A Docker image | Public repository, AGPL-3.0 core |
| Single sign-on | Enterprise | Free for 5 people, everyone on Business |
| Forges | GitHub, GitLab, Bitbucket | GitHub, GitLab, Bitbucket Cloud |
| IDE review | VS Code, JetBrains, Cursor, Windsurf | None |

## What "self-hosted" covers in each product

In Bito's documentation the thing you run is the review agent. The access key it needs is issued by Bito's service.

In Celmis everything runs on your machine: the web application, the reviewer, the index, Postgres and the vector store. There is no telemetry. Outbound calls go to your Git host, to OSV.dev and the package registries for the dependency audit, and to the model provider you configure. That can be a cloud provider with your key or a local server such as Ollama, vLLM or llama.cpp. With a local server, an installation works in a closed network.

## Codebase context: two approaches

Bito sells codebase understanding as AI Architect, a knowledge graph of the codebase with its own usage-based pricing that the page asks you to contact sales for. Cross-repository impact analysis in review is listed on the Enterprise plan.

Celmis includes its index in every plan. The index is a symbol graph built with tree-sitter and no model. It also stores contracts between repositories, meaning the HTTP routes served and called and the packages published and imported, for Python, TypeScript and JavaScript, Go and Java. Review uses those contracts to name the consumers of a route that a pull request removes or changes. It is not a graph of every function call.

The same index answers questions across repositories with citations, feeds a dependency audit with a CycloneDX SBOM and serves coding agents through an [MCP server](/mcp/).

## Where Bito is the better choice

- **You want review in the editor.** Bito lists four IDE families. Celmis has no IDE plugin for review and no code completion.
- **You want a hosted product.** Bito runs it for you. Celmis always needs a machine.
- **You want a stated support response.** Bito's page promises a response within 24 hours. Celmis support is best effort by email.
- **Your review process leans on Confluence or Google Docs.** Bito lists both on Professional. The Celmis documentation mentions neither.
- **You have more than 200 developers.** Bito's Enterprise plan is built for that, with SAML. Celmis above 200 seats is agreed individually.

## Review behaviour

A Celmis review approves only when the repository turns on `approve_when_clean`. Fixes arrive as pull requests that Celmis opens and never merges.

On the Martian Code Review Bench offline set Celmis is 17th of 50, which our own site calls not flattering. We give no number for Bito. Test both on a real pull request.

## When Celmis is the wrong choice

- A hosted service is acceptable and nobody wants to maintain a server.
- Developers expect review comments in the IDE before they push.
- You need a vendor with SAML, a support commitment and a contract today.

## Prices in one place

The [pricing page](/pricing/) has the Celmis plans. The [comparison page](/compare/) sets Bito's published figures beside those of other vendors. See also the [CodeRabbit](/coderabbit-alternative/) and [Greptile](/greptile-alternative/) comparisons.

## Try it

A clone, one setup script and one `docker compose` command bring up Celmis on a machine with Docker and about 4 GB of free RAM. The [guide](/docs/guide/) covers the install, the model key and the first review.

## Sources

Read on 21 December 2026.

- Bito pricing: https://bito.ai/pricing/
- Bito self-hosted prerequisites: https://docs.bito.ai/ai-code-reviews-in-git/install-run-as-a-self-hosted-service/prerequisites
- Bito webhooks service install: https://docs.bito.ai/ai-code-reviews-in-git/install-run-as-a-self-hosted-service/install-run-via-webhooks-service
- Celmis source and benchmark results: https://github.com/Celmis-labs/Celmis
