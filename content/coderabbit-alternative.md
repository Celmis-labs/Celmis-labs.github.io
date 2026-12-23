CodeRabbit can be self-hosted, but only on its Enterprise plan and, according to its own documentation, for customers with 500 or more user seats. Celmis is a self-hosted alternative for teams below that line: it runs under `docker compose` on one machine, is free for five people and costs $15 or $29 a seat a month after that. It has no hosted edition, so if a cloud service is acceptable to you, CodeRabbit is the simpler choice.

Everything below about CodeRabbit is a short paraphrase of its own pages as read on 21 December 2026. The links are at the bottom.

## What CodeRabbit publishes about self-hosting

The self-hosted page says the feature is part of the Enterprise plan only, and names the threshold: Enterprise customers with 500 or more user seats. The product ships as a container image that the customer runs in its own environment. A bring-your-own-model option connects it to the customer's model provider. Detailed deployment instructions are given to Enterprise customers during onboarding, so they are not on the public page.

The price of that plan is not published. The pricing page says Enterprise is set by an annual commitment and asks you to make contact.

For the cloud service the page lists pay-per-review plans: Essentials at $1 a review and Advanced at $3 a review, with a cap on the base charge per review. Seat prices of $24 to $90 a developer a month remain for existing subscriptions. Reviews of public repositories are free, and there is a 14-day trial.

## Side by side

| | CodeRabbit | Celmis |
|---|---|---|
| Where it runs | Vendor cloud. Self-hosted container for Enterprise customers with 500 or more seats | Your machine only, under `docker compose`. No hosted edition |
| Price to self-host | Not published. Annual Enterprise commitment | $0 for up to 5 people. $15 a seat a month for 6 to 50, $29 for 6 to 200, billed yearly |
| Source | Container image supplied to Enterprise customers | Public repository, AGPL-3.0 core |
| Forges | GitHub, GitLab, Bitbucket and Azure DevOps, cloud and self-managed | GitHub, GitLab including self-managed, Bitbucket |
| Model | A bring-your-own-model option is described for the self-hosted edition | Always your own provider and key, or a local model server |
| Beyond PR review | Add-on products are listed and billed separately, among them Deep Scan and Agent | Questions across repositories, dependency audit with an SBOM, fix pull requests, an MCP server |

## What Celmis does differently

Celmis indexes all of a team's repositories once into a symbol graph, built with tree-sitter and no model. Review is one reader of that index. The others are questions across repositories with file and line citations, a dependency and CVE audit that produces a CycloneDX SBOM, fixes opened as pull requests, and an [MCP endpoint](/mcp/) for coding agents such as Claude Code, Cursor and Codex.

In review, the index is used to look past the repository being changed. Celmis records the HTTP routes each repository serves and calls, and the packages it publishes and imports, for Python, TypeScript and JavaScript, Go and Java. When a pull request removes a route or changes its method or path, the review names the consumers in other repositories with file and line. This is built from those contracts. It is not a graph of every function call, and repositories without these facts are reported as not checked.

The review is meant to be quiet. Findings below the repository's comment level never reach the pull request. A review approves only when the repository turns on `approve_when_clean`. Review and fixes never merge a pull request. Only the [Software Factory](/software-factory-issue-to-merged-pr/), at autonomy level L2 and if you turn it on, merges its own pull requests.

Outbound calls go to the model provider you configure, to your forge, and to OSV and the package registries for the dependency audit. The model can be a local server such as Ollama, vLLM or llama.cpp. An install without internet access empties the list of allowed outbound hosts and opens the local network, so only servers inside it are reached.

## Where CodeRabbit is the better choice

- **You want a hosted service.** CodeRabbit installs on a repository and reviews it with nothing to run. Celmis always needs a machine and someone to look after it.
- **You use Azure DevOps.** CodeRabbit lists it. Celmis works with GitHub, GitLab and Bitbucket only.
- **You pay per review, not per seat.** For a team with few pull requests, $1 a review in the cloud can come to less than a seat licence.
- **You maintain a public project.** CodeRabbit reviews public repositories for free.
- **You have 500 seats or more.** Then CodeRabbit's self-hosted edition is open to you, with a vendor contract and premium support behind it. Celmis is a small project with best-effort email support.

## What the benchmark says

Celmis is 17th of 50 on the Martian Code Review Bench offline set, and our own site calls that position not flattering. Martian publishes the per-tool evaluations for that set, so you can look up both rows yourself. One benchmark does not say which reviewer suits your code. Run both on a real pull request before deciding.

## When Celmis is the wrong choice

- Your code may leave your network and you would rather not run a server.
- You need a vendor with a support contract and a guaranteed response time.
- You need review on Azure DevOps.
- You only want pull-request comments. The index, the audit and the MCP server are then machinery you will not use.
- You need more than 200 seats today. That is agreed individually, not bought from a price list.

## Cost for a team of ten

Ten people on Celmis Team is $1,800 a year, plus what your model provider charges. The [pricing page](/pricing/) has the plans, and the [comparison page](/compare/) puts the published self-hosted prices of several products next to each other.

## Try it

Install takes one clone, one setup script and one `docker compose` command on a machine with Docker and about 4 GB of free RAM. The [guide](/docs/guide/) covers install, connecting a forge and the first review.

## Sources

Read on 21 December 2026.

- CodeRabbit pricing: https://www.coderabbit.ai/pricing
- CodeRabbit self-hosted documentation: https://docs.coderabbit.ai/self-hosted/github
- CodeRabbit supported platforms: https://docs.coderabbit.ai/platforms
- Martian Code Review Bench, offline results: https://github.com/withmartian/code-review-benchmark
- Celmis source and benchmark results: https://github.com/Celmis-labs/Celmis
