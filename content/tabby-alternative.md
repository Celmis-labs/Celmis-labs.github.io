The Tabby repository on GitHub is archived. When we checked on 23 December 2026 it was read-only, its last commit was on 30 June 2026 and its last release, v0.32.0, came out on 25 January 2026. A running Tabby server keeps working, but it will not get fixes from upstream. If you used Tabby for code completion, Celmis does not replace that. If you used it to ask questions about your own repositories, or to give your editor context from them, Celmis covers that part and adds pull-request review and a dependency audit.

What follows about Tabby is paraphrased from its repository, licence files and documentation as read on 23 December 2026. Links are at the end.

## What Tabby published

- **Licence.** The code is Apache-2.0, except the `ee/` directory. That directory is under the Tabby Enterprise licence, which needs an agreement with TabbyML for production use.
- **Editions.** The documentation names Community, Team and Enterprise, with Team and Enterprise as paid tiers. We could not read a price on a TabbyML page.
- **Deployment.** Docker is the documented route. The Docker example runs on an NVIDIA GPU with a small completion model and a small chat model. Model backends include llama.cpp, Ollama, vLLM and OpenAI-compatible APIs.
- **Features.** Code completion in VS Code, JetBrains IDEs and Vim or Neovim. A chat called the Answer Engine, a code browser, and indexing of repositories, issues and merge requests as context for completion and chat.
- **Forges.** Repositories are added by Git URL, or through GitHub and GitLab with an access token. They are indexed for context. The documentation we read describes no pull-request review.
- **Single sign-on.** An Enterprise feature, with GitHub and Google OAuth.

## Tabby and Celmis in one table

| | Tabby | Celmis |
|---|---|---|
| State on 23 Dec 2026 | Repository archived, last release January 2026 | Maintained |
| Licence | Apache-2.0, with `ee/` under an enterprise licence | AGPL-3.0 core, with paid features under their own terms in the same repository |
| Code completion in the editor | Yes | No |
| Questions about your repositories | Answer Engine | Questions across repositories with file and line citations |
| Context for coding agents | IDE extensions | An [MCP server](/mcp/) with 64 tools for Claude Code, Cursor, Codex and other MCP clients |
| Pull-request review | Not described in the documentation | GitHub, GitLab and Bitbucket Cloud |
| Dependency and CVE audit | No | Yes, with a CycloneDX SBOM |
| Hardware | The documented Docker example uses an NVIDIA GPU | Docker and about 4 GB of free RAM. A GPU only if you run the model yourself |
| Models | Local models, or an OpenAI-compatible API | Your keys, or a local OpenAI-compatible server such as Ollama |

## What moves over and what does not

Celmis parses every connected repository once with tree-sitter, without a model, and keeps a symbol graph. Questions, review, the dependency audit and the MCP server all read that graph. If your team asked Tabby's Answer Engine where something is defined or how a feature works, Celmis answers the same kind of question, across all connected repositories, with a file and line for each claim.

Completion does not move over. Celmis has no editor plugin that suggests code as you type. Keep a completion tool for that, and point your coding agent at Celmis over MCP for the context.

Pull-request review is new rather than a replacement. Celmis reviews pull and merge requests on GitHub, GitLab and Bitbucket Cloud. Its index records the HTTP routes and packages each repository serves and uses, so a change that removes a route gets a review that names the repositories calling it.

## When Celmis is the wrong choice

- Completion is what you used Tabby for. Celmis does not do it.
- Your code is on a forge other than GitHub, GitLab or Bitbucket Cloud, and you want review.
- You have more than five people and cannot pay for seats. Celmis is free for five, then $15 a seat a month on Team or $29 on Business, billed yearly.
- You want the vendor to host it. Celmis has no cloud edition.

## Related pages

The [list of self-hosted AI code review tools](/self-hosted-ai-code-review-tools/) covers twelve reviewers with their prices and licences. The [Sourcegraph comparison](/sourcegraph-alternative/) covers self-hosted code search, and the [MCP page](/mcp/) lists what coding agents can ask.

## Try it

Celmis needs Docker with Compose v2 and about 4 GB of free RAM. The [guide](/docs/guide/) walks through the install and the forge connection.

## Sources

Read on 23 December 2026.

- Tabby repository and README: https://github.com/TabbyML/tabby
- Tabby licence files: https://github.com/TabbyML/tabby/blob/main/LICENSE and https://github.com/TabbyML/tabby/blob/main/ee/LICENSE
- Tabby release v0.32.0: https://github.com/TabbyML/tabby/releases/tag/v0.32.0
- Tabby editions: https://tabby.tabbyml.com/docs/administration/license/
- Tabby Docker install: https://tabby.tabbyml.com/docs/quick-start/installation/docker/
- Tabby repository context: https://tabby.tabbyml.com/docs/administration/context/
- Tabby single sign-on: https://tabby.tabbyml.com/docs/administration/sso/
- Celmis source: https://github.com/Celmis-labs/Celmis
