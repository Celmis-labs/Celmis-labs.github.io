To detect a breaking API change across repositories in a pull request, the reviewer has to know who consumes the thing being changed, and that knowledge has to exist before the pull request is opened. Celmis records it at indexing time as contract facts, then compares the old and the new definition during review and names the consumers in the workspace's other repositories with file and line. An opt-in commit status, `celmis/breaking-change`, can hold the merge.

## What is recorded at indexing time

For every repository, indexing writes four kinds of fact next to the symbol graph. No model takes part.

| Fact | Read from |
|---|---|
| Routes the repository serves | FastAPI, Flask, Starlette, Express and Fastify, Next.js `app/**/route.ts` and `pages/api`, Go `net/http`, gin, chi, echo, Spring `@*Mapping` |
| HTTP calls it makes | httpx, requests, aiohttp, fetch, axios, Go `http.*`, RestTemplate, WebClient |
| Packages it publishes | pyproject, package.json, go.mod, Maven |
| External packages it imports | the import, plus the calls of the imported names |

That covers Python, TypeScript and JavaScript, Go and Java. At review time only repositories of the same workspace are consulted. In `multi_tenant` mode nothing of another workspace is even loaded.

A repository indexed before release 3.1.19 has no such facts. Nothing reindexes it automatically. Use "Index all" or the reindex job, and incremental sync keeps the facts current afterwards.

## What counts as breaking

The check pairs the old and the new definition, from the base and head file contents, or from the diff when those are not available. It flags:

- a removed public function, class, method or route;
- a removed parameter;
- a newly required parameter;
- reordered positional parameters;
- in Python, a renamed parameter, because callers pass keywords;
- a route whose method or path changed.

It does not flag a change of the body only, a new optional parameter, a private name, or a symbol moved to another file that the same pull request changes.

## Strong and weak links

Each link gets a strength, and the strength decides what happens next.

**Routes.** A call consumes a route when the method and the path are compatible. `{id}`, `:id`, `<int:id>` and `*` are treated as the same wildcard. The link is strong when the called host belongs to the owning repository: a compose service built from it, a host named like it, a `BILLING_URL` style variable, or an entry in `IMPACT_HOST_MAP`. A matching path alone is weak. So is a call that carries a prefix the route does not.

**Packages.** A repository consumes a symbol when it imports the package that publishes the symbol's file. The link is strong when the importing file calls the changed name and the imported module is the one that defines it. A Python package `__init__` that re-exports the name counts. A JavaScript subpath or a Go package path must name the file or its directory. An import of the same package through another module is weak.

A call whose path has no literal segment, such as `f"{BASE}/{endpoint}"`, is never strong.

Severity follows strong consumers only: one is a warning, two or more an error, five or more critical. Weak links are informational and never notify.

When your hosts do not reveal the repository, tell Celmis which host is which service in `.env`:

```bash
# JSON, host to repository slug
IMPACT_HOST_MAP={"api.example.com": "billing-service"}
```

## Turn on the merge gate

The check runs as part of the review. The gate is a separate switch, `breaking_change_gate`, and it is off everywhere by default. Turn it on for one repository on its review page, or for all of them on the workspace defaults page. The field has the same name in the API.

With the gate on, the review sets a commit status on the head of the pull request:

```text
celmis/breaking-change   failure   N breaking change(s) with consumers in other repositories
celmis/breaking-change   success   No breaking change with consumers found
```

Then make it required on the code host:

- **GitHub.** Settings, Branches, the rule for the target branch, "Require status checks to pass", add `celmis/breaking-change`.
- **GitLab.** The status appears on the merge request, but GitLab has no branch rule that requires an arbitrary commit status. Use "Pipelines must succeed" only if the status is part of your pipeline, or an external status check (Ultimate) that reads it. Otherwise it is advisory.
- **Bitbucket Cloud.** Repository settings, Branch restrictions, "Minimum number of successful builds for the last commit with no failed builds", set to 1.

The token that posts comments must also be allowed to write commit statuses. If it is not, the review says so and carries on.

## What "not checked" means

A lookup can fail to cover a repository for four reasons: it has no recorded facts yet, the lookup failed, the files were compared from the diff alone, or the changed repository itself is not indexed.

Celmis does not report those as "no consumers". The review carries an informational finding that says how many repositories were not checked, and the status description reads:

```text
Contract change found; N repositories not checked
```

The status is still **success** in that case. A required check that stayed red on an old index would block every merge. Strong consumers still fail it. And when the check could not finish at all, no status is written, so a required check stays pending instead of showing a verdict nobody reached.

Read a green status with a "not checked" description as a prompt to reindex, not as proof.

Two smaller checks run beside it. The review flags values the change removes that other repositories still hardcode, and deploy files that point at the changed repository.

## What it does not do

- It does not follow every function call between repositories. The links are contracts: HTTP routes and packages. The documentation lists no other kind.
- It does not resolve fully dynamic URLs. A path built only from variables is never a strong link.
- It does not look outside the workspace. A consumer in another company, or in a repository you did not connect, is invisible.
- It does not use this logic for questions. In the chat and over MCP, lookups across repositories match names, which is a heuristic, and the answer says so. See [cross-repository code search](/cross-repository-code-search/).

## FAQ

### Does the breaking-change check use a language model?

Consumers come from facts recorded at indexing time, not from a model and not from a same-name search. The check compares definitions and matches routes to calls and packages to imports.

### Can it block a merge on GitLab?

Not by a branch rule, because GitLab cannot require an arbitrary commit status. The status is shown on the merge request and is advisory unless your pipeline or an external status check reads it.

### Why is the status green when repositories were not checked?

Because a required check that fails on a stale index would block every merge. The description says how many repositories were not checked, and strong consumers still turn it red.

The review settings are described in the [review settings reference](https://github.com/Celmis-labs/Celmis/blob/main/docs/REVIEW_SETTINGS.md#breaking-changes-across-repositories), the wider review setup in [self-hosted AI code review](/self-hosted-ai-code-review/), and plans on the [pricing page](/pricing/). More pages like this are under [guides](/guides/).
