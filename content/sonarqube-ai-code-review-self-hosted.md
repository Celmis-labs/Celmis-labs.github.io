SonarQube Server is Sonar's self-managed static analysis product. Its own documentation describes AI CodeFix for suggesting fixes to issues it finds, and points to a separate product, Gitar, for AI pull request review. Celmis is a self-hosted AI reviewer for pull requests that does not replace static analysis, so the two can run side by side.

Everything below about SonarQube is a short paraphrase of Sonar's own pages as read on 21 December 2026. The links are at the bottom.

## What Sonar publishes

The plans and pricing page describes SonarQube Server as Sonar's self-managed static analysis solution. Server editions are priced per instance per year, based on lines of code. No Server prices are listed on that page. Community Build is described as open source, for developers and small teams.

The AI capabilities page for SonarQube Server covers three things:

- **AI CodeFix** uses an LLM to suggest fixes for issues found during analysis. The instance admin picks the provider: Sonar's hosted models, the customer's own Azure OpenAI or AWS Bedrock model, or a self-hosted gateway.
- **AI pull request review** is pointed to Gitar, which the page describes as a separate Sonar product for AI-powered pull request review and CI failure analysis. The page does not say Gitar is included in any SonarQube Server edition.
- **Agents.** Hunter Agent and Remediation Agent are available in the Enterprise and Data Center editions, each with a separate subscription, and run as separate containers on the customer's infrastructure. The self-hosted SonarQube MCP Server works with Server 2025.1 and later, whatever the edition.

The AI CodeFix setup page adds limits. It is available only in the Enterprise and Data Center editions, for Java, JavaScript, TypeScript, Python, HTML, CSS, C# and C++, and only for a select set of rules. With Azure OpenAI, AWS Bedrock or a self-hosted OpenAI-compatible gateway (Ollama, LiteLLM and vLLM are named as examples) the instance needs no internet access, only a route to the model endpoint. Sonar-hosted models need internet access to api.sonarqube.io.

## Side by side

| | SonarQube Server | Celmis |
|---|---|---|
| Main job | Static analysis of code, with AI suggestions for fixing issues it found | Reviewing pull requests with an LLM, plus questions, dependency audit and fixes over one index |
| Where it runs | Self-managed | Your machine only, under `docker compose`. No hosted edition |
| AI pull request review | Described as a separate product, Gitar | The core feature. Your own provider key or a local model server (Ollama, vLLM, llama.cpp) |
| Rule-based code analysis | Yes, that is the product | No. Celmis does not claim to be a general rule-based static analyser |
| Price | Per instance per year by lines of code. Not listed on the page | $0 for up to 5 people. $15 or $29 a seat a month, billed yearly |
| Source | Community Build is open source | Public repository, AGPL-3.0 core |
| MCP | Self-hosted MCP Server for Server 2025.1 and later | An MCP server with 64 tools over one index of all your repositories |

## What Celmis does differently

Celmis indexes all of a team's repositories once into a symbol graph, built with tree-sitter and no model. Review is one reader of that index. The others are questions across repositories with file and line citations, a dependency audit that produces a CycloneDX SBOM, and fixes opened as pull requests. Supported forges are GitHub, GitLab and Bitbucket, through a token, or any repository by clone URL.

The model does the reviewing. The deterministic checks are a short, fixed list decided by reading files with no model: `install_script`, `python_build_hooks`, `cargo_build_script`, `non_registry`, `suspect_name`, `lock_drift` and `cross_repo_drift`. They concern dependency provenance, not code style or bugs. CVE scanning is handed to OSV-Scanner plus the ecosystem auditors: pip-audit, npm audit, govulncheck and cargo audit.

Across repositories, Celmis links code through contracts: HTTP routes served and called, and packages published and imported, for Python, TypeScript and JavaScript, Go and Java. Review uses these. It is not a graph of every function call.

The review is meant to be quiet. Findings below the repository's comment level never reach the pull request. A review approves only when the repository turns on `approve_when_clean`. Review and fixes never merge a pull request. Only the [Software Factory](/software-factory-issue-to-merged-pr/), at autonomy level L2 and if you turn it on, merges its own pull requests.

## Where SonarQube is the better choice

- **You need static analysis.** Rules, quality gates and issue tracking on code are what SonarQube is for. Celmis has no equivalent rule set.
- **You want fix suggestions tied to analysis rules.** AI CodeFix works on issues Sonar itself found. Celmis does not claim that.
- **You need a vendor.** Sonar sells editions with support. Celmis support is best-effort email.

## When Celmis is the wrong choice

- You need rule-based analysis of code quality or security. Keep SonarQube for that, or add it.
- You do not want to run a server or look after a Postgres and a vector store.
- You want a hosted service. Celmis has none.
- You need a support contract with a guaranteed response time.

## Cost for a team of ten

Ten people on Celmis Team is $1,800 a year, plus what your model provider charges. SonarQube Server prices depend on lines of code and are not published on the page above, so this page does not compare them. The [pricing page](/pricing/) has the Celmis plans.

## Try it

Install takes one clone, one setup script and one `docker compose` command on a machine with Docker and about 4 GB of free RAM. The [guide](/docs/guide/) covers install, connecting a forge and the first review. To connect a model you run yourself, see [AI code review with local models](/ai-code-review-local-models/).

## Sources

Read on 21 December 2026.

- Sonar plans and pricing: https://www.sonarsource.com/plans-and-pricing/
- SonarQube Server AI capabilities: https://docs.sonarsource.com/sonarqube-server/ai-capabilities
- Enable AI CodeFix: https://docs.sonarsource.com/sonarqube-server/2026.6/instance-administration/ai-features/enable-ai-codefix
- Celmis source: https://github.com/Celmis-labs/Celmis
