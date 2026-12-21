Kodus and Celmis are both open source under AGPL-3.0, both run under Docker on a machine you control, and both use your own model keys. The practical difference is scope and where the free edition stops: Kodus Community has no limit on users but caps rules and plugins, while Celmis is free for five people and adds an index of all your repositories that review, questions, dependency audit and coding agents share. If pull-request review is all you need and your team is larger than five, Kodus Community costs less.

What follows about Kodus is paraphrased from its pricing page and repository as read on 21 December 2026. Links are at the end.

## What Kodus publishes

The pricing page lists three plans.

- **Community** is free and can be self-hosted or hosted by Kodus. Users are unlimited, and so are pull requests reviewed with your own API key. It allows up to 10 Kody Rules and up to 3 active plugins.
- **Teams** is $10 a developer a month plus AI usage. The page lists it as hosted by Kodus only. It removes the rule and plugin limits and adds custom agents and engineering metrics.
- **Enterprise** is priced by sales and can be self-hosted. It adds single sign-on, role-based access control, audit logs and analytics.

The repository's licence file splits the code in two. Everything outside the enterprise code is AGPL-3.0. Files with `.ee.` in the name or under an `ee/` directory fall under a separate Kodus enterprise licence. That licence lets self-hosted Community users run the unmodified enterprise code that Community features need.

The README says Kodus reviews pull requests on GitHub, GitLab, Bitbucket, Azure DevOps and Forgejo, and connects to a self-managed GitLab or Forgejo. It runs with Docker on a VM with at least 2 CPU cores, 8 GB of RAM and 60 GB of disk. Models come from OpenAI, Anthropic, Google Gemini, Vertex AI or any OpenAI-compatible endpoint, and the README says it can use a model you host yourself. A self-hosted instance sends one anonymous heartbeat a day, which an environment variable turns off.

## Kodus and Celmis in one table

| | Kodus | Celmis |
|---|---|---|
| Licence | AGPL-3.0, with enterprise files under a separate licence | AGPL-3.0 core, with paid features under their own terms in the same repository |
| Hosted edition | Yes, on Community, Teams and Enterprise | None |
| Free self-hosted edition | Unlimited users. 10 rules, 3 plugins | Up to 5 people. Review analytics is a paid feature |
| Paid self-hosting | Enterprise, price from sales | $15 a seat a month for 6 to 50 seats, $29 for 6 to 200, billed yearly |
| Single sign-on | Enterprise | Free for 5 people, everyone on Business |
| Forges | GitHub, GitLab, Bitbucket, Azure DevOps, Forgejo | GitHub, GitLab, Bitbucket Cloud |
| Models | Your keys, or an OpenAI-compatible endpoint | Your keys, or a local OpenAI-compatible server |
| Telemetry | One anonymous daily heartbeat, can be disabled | None |
| Beyond review | Rules in plain language, tracked issues, metrics, a CLI for local review | Questions across repositories, dependency audit with an SBOM, fix pull requests, MCP server |

## Two different shapes of product

Kodus is built around the review itself. Teams write Kody Rules in plain language, and unimplemented suggestions from closed pull requests are tracked as issues.

Celmis is built around an index. It parses every connected repository once with tree-sitter and no model, and stores a symbol graph. Review reads that graph. So do questions that span repositories with file and line citations, a dependency and CVE audit that produces a CycloneDX SBOM, and an [MCP endpoint](/mcp/) that coding agents such as Claude Code, Cursor and Codex query.

The index also records contracts between repositories: the HTTP routes each one serves and calls, and the packages it publishes and imports. This covers Python, TypeScript, JavaScript, Go and Java. A pull request that removes a route or changes its path gets a review that names the consuming repositories with file and line. These links come from contracts and are used in review. They are not a graph of every function call.

A Celmis review approves only when the repository turns on `approve_when_clean`. Celmis opens pull requests for fixes and never merges them.

## Where Kodus is the better choice

- **Your team is larger than five and the budget is zero.** Kodus Community has no user limit. Celmis asks for a licence from the sixth person.
- **You use Azure DevOps or Forgejo.** Kodus lists both. Celmis does not support either.
- **You want a hosted option to start with.** Kodus offers one on every plan. Celmis has no cloud edition.
- **You want review before the pull request.** Kodus documents a CLI that reviews local changes. Celmis reviews pull and merge requests.
- **You want engineering metrics.** Kodus lists delivery metrics in its Cockpit on the paid plans.

## Where the limits differ

Kodus limits configuration: ten rules and three plugins. Celmis limits head count: five people. Above the free edition, Celmis publishes a seat price for self-hosting and Kodus does not. Twenty people on Celmis Team is $3,600 a year, plus your own model costs.

## What the benchmark says about Celmis

Celmis is 17th of 50 on the Martian Code Review Bench offline set. Our own site calls that position not flattering. We publish no figure for Kodus here. Run both tools on one of your own pull requests before choosing.

## When Celmis is the wrong choice

- You need only pull-request comments. The index, the audit and the MCP server would run unused.
- You have more than five people and cannot pay for seats.
- Your code is on Azure DevOps, Forgejo or another forge outside GitHub, GitLab and Bitbucket Cloud.
- You want the vendor to host it.

## Related pages

Plans are on the [pricing page](/pricing/), and other vendors' published prices on the [comparison page](/compare/). The [PR-Agent comparison](/pr-agent-alternative/) covers another free open-source reviewer.

## Try it

Celmis needs Docker with Compose v2 and about 4 GB of free RAM. The [guide](/docs/guide/) walks through the install and the forge connection. `analyzer review` posts nothing unless you add `--post`.

## Sources

Read on 21 December 2026.

- Kodus pricing: https://kodus.io/pricing/
- Kodus repository and README: https://github.com/kodustech/kodus-ai
- Kodus licence file: https://github.com/kodustech/kodus-ai/blob/main/license.md
- Celmis source and benchmark results: https://github.com/Celmis-labs/Celmis
