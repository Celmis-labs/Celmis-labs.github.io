For a self-managed GitLab, GitLab's documentation lists Duo's merge request review under the Premium and Ultimate tiers, paid for with a Duo Enterprise seat or with GitLab Credits. Celmis is a separate self-hosted service that connects to a self-managed GitLab with a token, posts reviews to merge requests and uses your own model provider or a local model. It is free for five people. If you already pay for Duo and all your code lives in GitLab, Duo is the more direct route, and its public benchmark result is higher than ours.

The GitLab facts below are paraphrased from GitLab's pricing page and documentation as read on 21 December 2026.

## How Duo reviews a merge request

GitLab's documentation describes two review features.

**GitLab Duo Code Review** is the single-pass one. It requires the GitLab Duo Enterprise add-on, a seat-based add-on for Premium or Ultimate that is bought through GitLab's sales team.

**Code Review Flow** is the agentic one, part of the Duo Agent Platform. It needs no add-on and is billed in GitLab Credits to the user who requests the review. It became generally available in GitLab 18.8 and is offered on GitLab.com, Self-Managed and Dedicated. The documentation lists the Free tier for GitLab.com only.

A review starts when someone assigns `@GitLabDuo` as a reviewer or mentions it. Custom instructions live in an `mr-review-instructions.yaml` file. A Standard review can read files and search code in other projects that Duo can access when the change depends on them.

The pricing page lists Premium at $29 a user a month, billed annually, for Self-Managed too. Ultimate is priced by sales. A credit is $1 at list rate.

## Running Duo on your own models

GitLab Duo Self-Hosted lets a self-managed instance run its own AI gateway and its own models, so prompts and responses stay in your network. It needs Premium or Ultimate. The documentation ties it to the Duo Enterprise add-on with seat-based pricing. The Agent Platform variant is billed by usage with an online licence, where only billing metadata goes to GitLab, or under an agreement with an offline licence.

Supported model families include Claude, GPT, Llama 3, Mistral and Qwen, served through platforms such as vLLM, AWS Bedrock and Azure OpenAI. Any model behind an OpenAI-compatible endpoint is accepted as a beta. The Code Review Flow page adds one caution: GitLab has not tested Standard reviews with self-hosted models.

## The two side by side

| | GitLab Duo on Self-Managed | Celmis |
|---|---|---|
| Where it lives | Inside GitLab | A separate service beside it, under `docker compose` |
| What you need first | A tier that includes it, listed as Premium or Ultimate, then a Duo Enterprise seat or GitLab Credits | A GitLab token and a model key or local model |
| Published price | Premium $29 a user a month. Credits $1 each at list. Duo Enterprise and Ultimate through sales | $0 up to 5 people. $15 or $29 a seat a month above that, billed yearly |
| Forges | GitLab | GitHub, GitLab, Bitbucket |
| Own models | Yes, with Duo Self-Hosted and its own AI gateway | Yes, in every plan. Ollama, vLLM, llama.cpp or a cloud provider |
| Offline | Offline licence, by agreement | Licence is a signed token checked offline. No telemetry |
| Other repositories in review | Standard reviews can read other projects Duo can access | Consumers found through recorded routes and packages |
| Beyond review | Code Suggestions, Agentic Chat and other Duo features in GitLab | Questions across repositories, dependency audit with an SBOM, fix merge requests, MCP server |

## What Celmis adds next to GitLab

Celmis indexes every repository you connect into one symbol graph, built with tree-sitter and no model. For each repository it records the HTTP routes it serves and calls and the packages it publishes and imports, in Python, TypeScript and JavaScript, Go and Java. When a merge request removes a route, changes its method or path, or makes a parameter required, the review names consumers in the workspace's other repositories with file and line, up to ten per change. An opt-in commit status, `celmis/breaking-change`, fails when strong consumers exist. This covers contracts. It is not a graph of every function call.

The index does not stop at GitLab. A team with some services in GitLab and others in GitHub or Bitbucket gets one index over all of them, and the same questions, review and dependency audit everywhere.

Coding agents read that index over [MCP](/mcp/).

Review comments stay below a threshold you set. Findings under the repository's comment level never reach the merge request, and a review approves only when the repository turns on `approve_when_clean`. Celmis opens merge requests for fixes. It never merges one. Only the [Software Factory](/software-factory-issue-to-merged-pr/), at autonomy level L2 and if you turn it on, merges its own merge requests.

## Where GitLab Duo is the better choice

- **Everything is in GitLab and you already pay for Duo.** Then review is a reviewer assignment away, with no second system to install, secure and upgrade.
- **You want one vendor.** Duo comes with GitLab's support and contract. Celmis is a small project with best-effort email support.
- **You want AI in the editor and the pipeline too.** Duo includes Code Suggestions and chat. Celmis has no code completion.
- **Benchmark position matters to you.** Celmis is 17th of 50 on the Martian Code Review Bench offline set, which our own site calls not flattering. Martian's published evaluations include a GitLab row you can compare it with.
- **You need a formal offline licence agreement** with the forge vendor itself.

## When Celmis is the wrong choice

- You want fewer systems, not one more. Celmis is six services to keep running, with Postgres and Qdrant bundled.
- You need code completion or an assistant inside the GitLab interface.
- You are on GitLab.com and happy there. Celmis has no hosted edition, so you would run a server only for this.
- You need guaranteed support response times.

## Cost

Ten people on the Team plan pay $1,800 a year, plus their own model costs. Details are on the [pricing page](/pricing/), and the [comparison page](/compare/) covers other self-hosted review products.

## Try it

The [guide](/docs/guide/) explains the install and how to add a GitLab connection with a token. Point it at one project and request a review on a real merge request.

## Sources

Read on 21 December 2026.

- GitLab pricing: https://about.gitlab.com/pricing/
- GitLab Duo in merge requests: https://docs.gitlab.com/user/project/merge_requests/duo_in_merge_requests/
- Code Review Flow: https://docs.gitlab.com/user/duo_agent_platform/flows/foundational_flows/code_review/
- GitLab Duo Self-Hosted: https://docs.gitlab.com/administration/gitlab_duo_self_hosted/
- Supported models: https://docs.gitlab.com/administration/gitlab_duo_self_hosted/supported_models_and_hardware_requirements/
- GitLab Duo add-ons: https://docs.gitlab.com/subscriptions/subscription-add-ons/
- Martian Code Review Bench, offline results: https://github.com/withmartian/code-review-benchmark
