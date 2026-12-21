Qodana is JetBrains' static analysis product, and its Self-Hosted edition runs on your own servers. Its public pages list inspections and quality gates and do not mention AI code review. Celmis is a self-hosted AI pull request reviewer and code index. It does not replace IDE-grade inspections, so the two cover different ground.

Everything below about Qodana is a short paraphrase of JetBrains' own pages as read on 21 December 2026. The links are at the bottom.

## What JetBrains publishes

The buy page lists these plans:

- **Community** is free. It covers JVM, Android, Python, .NET, C and C++, with a baseline and quality gates.
- **Ultimate** is US $5.00 per active contributor a month, billed annually at $60, with a minimum of 3 contributors. It adds PHP, web (JavaScript and TypeScript) and Go.
- **Ultimate Plus** is US $15.00 per active contributor a month, billed annually at $180. It adds license audit, vulnerable dependency and API checks, an Insights dashboard, SSO, a public API and taint analysis.
- **Self-Hosted** has custom pricing and a minimum of 5 active contributors. It includes all Ultimate Plus features and runs on-premises through a CLI installer or a Kubernetes Helm chart.

The page says prices are approximate and the final price is shown at checkout. An active contributor is anyone who committed to a registered project in the last 90 days. Any CI system is supported on all plans, including GitHub Actions, GitLab, Jenkins and TeamCity. The page does not mention AI code review.

The self-hosting documentation describes two routes. The Docker route uses an installer CLI that deploys the stack on a single host, which needs at least 4 cores, 16 GB of RAM, 100 GB of disk and Docker 20.10.23 or later. The Helm route is configured through `values.yaml`. Sharing usage analytics is optional, and for offline use the installer images can be mirrored to an internal registry.

## Side by side

| | Qodana Self-Hosted | Celmis |
|---|---|---|
| Main job | Static analysis: inspections, quality gates, baseline | Reviewing pull requests with an LLM, plus questions, dependency audit and fixes over one index |
| Deploy | CLI installer on one host, or Kubernetes Helm chart | `docker compose` on one machine. No hosted edition |
| Host size | At least 4 cores, 16 GB RAM, 100 GB disk (Docker route) | About 4 GB of free RAM |
| AI pull request review | Not mentioned on the buy page | The core feature, with your own provider key or a local model server |
| Price | Custom. Minimum 5 active contributors | $0 for up to 5 people. $15 or $29 a seat a month, billed yearly |
| Counted by | Active contributors, who committed in the last 90 days | Seats |
| Source | Not stated on the pages read | Public repository, AGPL-3.0 core |

## What Celmis does differently

Celmis indexes 24 languages into a symbol graph with tree-sitter, and the infrastructure files next to them: Dockerfile, docker-compose, Helm, Kubernetes, Terraform and CI workflows. A file in a language without a parser is reported, not skipped silently. Repositories come from GitHub, GitLab or Bitbucket through a token, or by clone URL.

Review is LLM-based, using your own provider key or a local model server such as Ollama, vLLM or llama.cpp. A small set of deterministic checks, decided by reading files with no model, covers dependency provenance: `install_script`, `python_build_hooks`, `cargo_build_script`, `non_registry`, `suspect_name`, `lock_drift` and `cross_repo_drift`. CVE scanning is done by OSV-Scanner plus pip-audit, npm audit, govulncheck and cargo audit. Celmis writes a CycloneDX SBOM and a dependency inventory. It does not claim that any filing is adequate for compliance.

Across repositories, Celmis links code through contracts: HTTP routes served and called, and packages published and imported, for Python, TypeScript and JavaScript, Go and Java. It is not a graph of every function call. Review uses these links to name consumers in other repositories when a pull request changes a route.

## Where Qodana is the better choice

- **You want inspections.** Qodana is built on JetBrains inspections and quality gates. Celmis has no inspection engine and does not claim parity with one.
- **You want rule-based checks gating CI.** Quality gates and a baseline are Qodana features. Celmis reviews pull requests and has no rule-based quality gate.
- **You want license audit or taint analysis.** The buy page lists both under Ultimate Plus. Celmis has neither.
- **You want a vendor.** JetBrains sells the product with its own support. Celmis support is best-effort email.

## When Celmis is the wrong choice

- You need IDE-grade static analysis of code. Celmis is not that.
- You want a pull request reviewer with no server to run.
- You need a support contract with a guaranteed response time.
- You need more than 200 seats today. That is agreed individually, not bought from a price list.

## Cost for a team of ten

Ten people on Celmis Team is $1,800 a year, plus what your model provider charges. Qodana's published per-contributor prices, for ten active contributors, would be $600 a year on Ultimate and $1,800 on Ultimate Plus, before tax. Self-Hosted is custom, so no figure is given for it. The two prices buy different things, and the Qodana figures are approximate by JetBrains' own note. The [pricing page](/pricing/) has the Celmis plans.

## Try it

Install takes one clone, one setup script and one `docker compose` command on a machine with Docker and about 4 GB of free RAM. The [guide](/docs/guide/) covers install, connecting a forge and the first review. For an install without internet access, see [air-gapped AI code review](/air-gapped-ai-code-review/).

## Sources

Read on 21 December 2026.

- Qodana plans and pricing: https://www.jetbrains.com/qodana/buy/
- Qodana Self-Hosted requirements: https://www.jetbrains.com/help/qodana/shl-requirements.html
- Qodana Self-Hosted introduction: https://www.jetbrains.com/help/qodana/shl-introduction.html
- Celmis source: https://github.com/Celmis-labs/Celmis
