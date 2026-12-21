GitHub Copilot code review runs in GitHub's cloud on a model GitHub selects. GitHub's documentation says model switching is not supported for code review, and that Copilot is not currently available for GitHub Enterprise Server. Celmis is a self-hosted alternative for teams that need the reviewer on their own machine and the model calls on their own keys, including a local model. For a team that lives on GitHub.com and already pays for Copilot, the built-in review is the shorter path.

The facts about Copilot below are paraphrased from GitHub's documentation as read on 21 December 2026. Links are listed at the end.

## How Copilot code review is offered

Copilot code review is part of the paid Copilot plans. The documentation lists it for Copilot Pro, Pro+ and Max, and for Copilot Business and Copilot Enterprise licences. The Free plan does not include it.

The plans page gives $19 per granted seat a month for Business and $39 for Enterprise. Each seat carries a monthly allowance of AI credits: 1,900 on Business and 3,900 on Enterprise.

A review is not free within the seat. The documentation says each review of a pull request, or of code in an IDE, consumes AI credits. It gives average estimates per review by effort level: about $0.25 on Lite, $1.50 on Balanced and $10 on Max. The agentic parts run on GitHub Actions runners.

Reviews follow repository custom instructions, including `.github/copilot-instructions.md` and `AGENTS.md`. By default a Copilot review does not count toward required approvals. Copilot approvals can be turned on, and then its approving review counts.

## Own keys and own servers

GitHub documents a bring-your-own-key feature, in public preview, with Anthropic, AWS Bedrock, Google AI Studio, Microsoft Foundry, OpenAI, xAI and OpenAI-compatible providers. That page says it applies to Copilot Chat, Copilot CLI and IDEs. It does not list code review, and the code review page says the model cannot be switched.

There is no self-hosted Copilot. The plans page states that Copilot is not currently available for GitHub Enterprise Server.

## Comparison table

| | Copilot code review | Celmis |
|---|---|---|
| Where the review runs | GitHub's cloud, with GitHub Actions runners | Your machine, under `docker compose` |
| Self-hosted edition | None. Not available for GitHub Enterprise Server | The only edition |
| Model for review | Chosen by GitHub. Switching is not supported | Your provider and key, or a local OpenAI-compatible server |
| Price | $19 or $39 a seat a month, and each review draws AI credits | $0 up to 5 people. $15 a seat a month for 6 to 50, $29 for 6 to 200, billed yearly. Model usage goes to your provider |
| Forges | GitHub | GitHub, GitLab, Bitbucket Cloud |
| Approval | Does not count toward required approvals unless enabled | Approves only when the repository turns on `approve_when_clean` |
| Code completion | Yes, Copilot's main product | None |
| Other repositories | Can search related public repositories on GitHub.com, in public preview | Consumers in other repositories named, from route and package contracts |
| Source | A hosted GitHub service | Public repository, AGPL-3.0 core |

## What changes with your own keys

With Celmis the model bill is a line on your own provider account. Celmis adds nothing to it and has no credit system. A workspace can set a monthly spending cap that refuses further calls.

The provider can be a cloud service or a server you run, such as Ollama, vLLM or llama.cpp, for chat, review and embeddings. With a local server no code leaves the network. Celmis has no telemetry.

## What Celmis reviews against

Celmis indexes all of a team's repositories into a symbol graph, built with tree-sitter and no model. Per repository it also records the HTTP routes served and called and the packages published and imported, in Python, TypeScript and JavaScript, Go and Java.

In review these contracts link repositories. When a pull request removes a route, changes its method or path, or makes a parameter required, the review names the consumers in other repositories with file and line. It is not a graph of every function call, and a repository without such facts is reported as not checked.

The index also answers questions across repositories, backs a dependency audit with an SBOM, and serves coding agents over [MCP](/mcp/).

## Where Copilot is the better choice

- **You already pay for Copilot on GitHub.com.** Review is included in the licence, drawing on credits the seat carries. There is nothing to install.
- **You want completion, chat and review from one vendor.** Celmis has no code completion and no IDE autocomplete.
- **You want review before the push.** Copilot reviews code in VS Code, Visual Studio, JetBrains IDEs and Xcode. Celmis reviews pull and merge requests.
- **You have no one to run a server.** Celmis needs a Docker host and someone to update it.
- **You have more than 200 developers.** Copilot Business and Enterprise are priced per seat on a public page. Celmis above 200 seats is agreed individually.

## The benchmark, stated plainly

Celmis is 17th of 50 on the Martian Code Review Bench offline set. Our own front page calls that not flattering. We give no figure for Copilot. Try both on the same pull request.

## When Celmis is the wrong choice

- Your code is on GitHub.com and may be processed there. Copilot review is then simpler.
- You need an IDE assistant. Celmis is not one.
- You want review only and will not use the index.
- You need a support contract. Celmis support is best effort by email.
- Your forge is Azure DevOps or another host that Celmis does not support.

## Cost for ten people

Ten people on Celmis Team pay $1,800 a year for the licence, then their own model provider. Ten Copilot Business seats are $2,280 a year at the published price, with reviews drawing on the included credits. Copilot's sum also buys completion and chat. Plans are on the [pricing page](/pricing/), and other vendors are on the [comparison page](/compare/). See also [the GitLab Duo comparison](/gitlab-duo-alternative/).

## Try it

Celmis starts with one clone, one setup script and one `docker compose` command. The [guide](/docs/guide/) covers the install, the GitHub token and a dry-run review that posts nothing.

## Sources

Read on 21 December 2026.

- GitHub Copilot plans: https://docs.github.com/en/copilot/get-started/plans
- About Copilot code review: https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review
- Enabling custom models for Copilot: https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/enable-custom-models
- Celmis source and benchmark results: https://github.com/Celmis-labs/Celmis
