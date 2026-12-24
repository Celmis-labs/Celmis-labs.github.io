Graphite has no self-hosted edition. Its documentation says there is no deployment of its service that a customer can run in their own cloud, and that none is planned at the moment. If you need AI review of pull requests on your own servers, Celmis is one alternative for that part: it runs under `docker compose`, uses your model keys and is free for five people. It does not replace Graphite's stacked pull requests, review inbox or merge queue.

Everything said about Graphite here paraphrases its pricing page and documentation as read on 21 December 2026. The links are at the bottom.

## What Graphite is

Graphite is a code review platform for GitHub. Its pricing page lists a CLI for stacked pull requests, a review inbox, a merge queue, a chat assistant, an MCP server and a VS Code extension. AI Reviews, powered by Graphite Agent, read each pull request, point out likely bugs and suggest fixes.

The plans on the page:

- **Hobby** is free, for personal repositories, with limited AI reviews.
- **Starter** is $20 a user a month, billed annually. It covers all repositories of a GitHub organisation. AI reviews remain limited.
- **Team** is $40 a user a month, billed annually. It adds unlimited AI reviews, review customisation, automations and the merge queue.
- **Enterprise** is priced by sales. It adds SAML, an audit log, access controls and support for GitHub Enterprise Server.

The only Git host the pricing page names is GitHub.

## What Graphite says about hosting and data

The page on GitHub Enterprise Server answers the self-hosting question directly. No self-hosted deployment exists. Enterprise customers can connect Graphite's service to their own GitHub Enterprise Server through stable IP addresses and an allow list. That connection is set up by Graphite's support team and is not self-service.

The AI privacy page names Anthropic and OpenAI as the AI subprocessors. It says neither Graphite nor its subprocessors train models on customer data, and that AI features are opt-in. An organisation can ask support to block all AI features. The page does not mention using your own model keys.

## Side by side on the review part

| | Graphite | Celmis |
|---|---|---|
| Where it runs | Graphite's cloud | Your machine, under `docker compose` |
| Self-hosted edition | None | The only edition |
| Price | $20 or $40 a user a month, billed annually. Free Hobby plan | $0 up to 5 people. $15 a seat a month for 6 to 50, $29 for 6 to 200, billed yearly |
| Model | Anthropic and OpenAI as subprocessors | Your provider and key, or a local OpenAI-compatible server |
| Git hosts | GitHub. GitHub Enterprise Server on Enterprise | GitHub, GitLab, Bitbucket Cloud |
| Stacked pull requests | Yes, with a CLI | No |
| Merge queue | Yes, from the Team plan | No. Review never merges; the Software Factory merges its own pull requests only at autonomy L2 |
| AI review | Yes | Yes, with consumers in other repositories named |
| Other | Chat, MCP, VS Code extension, team insights | Questions across repositories, dependency audit with an SBOM, fix pull requests, MCP server |

## The honest scope of the swap

Most of what Graphite sells is workflow: how changes are split, queued, reviewed by people and merged. Celmis has none of that. A team that moves from Graphite to Celmis keeps its forge's own pull-request interface and loses stacking and the merge queue unless it gets them elsewhere.

What Celmis offers is an automated reviewer that stays inside your network, plus an index that other tools read.

- **Review.** Agents read the diff. Findings below the repository's comment level are not posted. A review approves only when the repository turns on `approve_when_clean`.
- **Across repositories.** The index records the HTTP routes each repository serves and calls and the packages it publishes and imports, for Python, TypeScript and JavaScript, Go and Java. A pull request that removes or changes a route gets the consuming repositories listed with file and line. These links come from contracts. They are not a graph of every function call.
- **Questions.** Answers across repositories carry file and line citations.
- **Dependencies and agents.** A CVE audit produces a CycloneDX SBOM, and coding agents read the same index over [MCP](/mcp/).
- **Fixes.** Celmis opens a pull request. A person merges it.

Review and questions use whatever model you configure: a cloud provider with your key, or a local server such as Ollama, vLLM or llama.cpp. Fixes run in an embedded Claude Code session with an Anthropic API key.

## Where Graphite is the better choice

- **Your team works in stacks.** Graphite's CLI and interface are built for stacked pull requests. Celmis does nothing for that.
- **You want a merge queue.** Graphite has one. Celmis has no merge queue: review and fixes never merge, and the Software Factory merges only its own pull requests, at autonomy L2.
- **You want a better human review interface.** Graphite lists a review inbox and notifications. Celmis posts into the forge's own interface.
- **You are a GitHub-only team and a cloud service is fine.** Graphite installs on the organisation and there is nothing to maintain.
- **You run GitHub Enterprise Server and need a vendor-supported connection.** Graphite documents one on Enterprise.

## What our benchmark position is

Celmis is 17th of 50 on the Martian Code Review Bench offline set, a position our site calls not flattering. We state no figure for Graphite.

## When Celmis is the wrong choice

- Stacking and a merge queue are why you use Graphite. Celmis replaces neither.
- Code may leave your network and you prefer not to run a server.
- You want code completion or an IDE assistant. Celmis has no autocomplete.
- You need a vendor support contract. Celmis support is best effort by email.

## Cost and related pages

Twelve people on Celmis Team pay $2,160 a year plus their own model usage. Plans are on the [pricing page](/pricing/). The [comparison page](/compare/) lists other vendors, and the [self-hosted review guide](/self-hosted-ai-code-review/) explains what to check before choosing any of them.

## Try it

You need Docker with Compose v2 and about 4 GB of free RAM. The [guide](/docs/guide/) covers the install, the forge token and the first review, including a dry run that posts nothing.

## Sources

Read on 21 December 2026.

- Graphite pricing: https://graphite.com/pricing
- Graphite and GitHub Enterprise Server: https://graphite.com/docs/github-enterprise-server
- Graphite AI privacy and security: https://graphite.com/docs/ai-privacy-and-security
- Graphite AI Reviews: https://graphite.com/docs/ai-reviews
- Celmis source and benchmark results: https://github.com/Celmis-labs/Celmis
