To detect a breaking API change across repositories in a pull request, the reviewer has to know who consumes the thing being changed, and that knowledge has to exist before the pull request is opened. Celmis records it at indexing time as contract facts, then compares the old and the new definition during review and names the consumers in the workspace's other repositories with file and line. An opt-in commit status, `celmis/breaking-change`, can hold the merge.

## An example

An illustration with made-up repositories, in the format the review posts. A workspace holds three repositories:

- `billing-service`, a FastAPI app that serves `GET /invoices/{invoice_id}`;
- `checkout-web`, which calls it with ``fetch(`${BILLING_URL}/invoices/${id}`)``;
- `reports`, a Python job that calls `httpx.get(f"http://billing-service/invoices/{inv}")`, where `billing-service` is the compose service built from the first repository.

A pull request in `billing-service` moves the route to `/v2/invoices/{invoice_id}`. Nothing in its own repository breaks, its tests pass, and a reviewer that reads only the diff has no reason to object. The Celmis review adds this finding on the changed route:

```text
Breaking change risk: GET /invoices/{} — 2 consumer(s)

Contract change touches `route` GET /invoices/{} (route `GET /invoices/{}` changed:
path /invoices/{} -> /v2/invoices/{}). 2 consumer(s) detected across other repositories:

  - `checkout-web` · `src/api/billing.ts:41` · http — GET /invoices/{}
  - `reports` · `jobs/monthly.py:88` · http — GET /invoices/{}
```

Path parameters are recorded as `{}`, so `{invoice_id}`, `${id}` and `{inv}` all match the same segment.

Both links are strong: `BILLING_URL` is named after the owning repository, and `billing-service` is the compose service built from it. Two strong consumers make the finding an error. With the merge gate on, the commit status reads `celmis/breaking-change failure`.

Had a third repository called a relative ``/invoices/${id}`` with no host, it would be listed with `(weak)` after it and would not count towards the severity.

No model produced any of this. The route, the two calls and the hosts were recorded when the repositories were indexed, and the review compared the old and the new route.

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

## How other reviewers do it

Several reviewers now check a pull request against other repositories. They differ in how they decide who the consumers are, and where they run. What follows is paraphrased from each vendor's own pages as read on 23 December 2026. Links are at the end.

| | How consumers are found | Where it runs | Plan |
|---|---|---|---|
| Celmis | Routes, HTTP calls, published packages and imports recorded at indexing time, without a model. Python, TypeScript and JavaScript, Go, Java | Your machine, under Docker Compose | Every plan, free for 5 people |
| Qodo | Relationships between repositories, discovered by Qodo or defined by your team | Qodo's cloud. On-premises is an Enterprise option, and the cross-repo page does not say it is included there | Cross-repo review is in beta. The pricing page lists its context engine on Pro Team and Enterprise |
| Gitar, now part of Sonar | A summary of each repository, used to shortlist the affected ones, then a read of the relevant files. Ties include routes, events, enum values, error codes, wire fields and database columns | Gitar's cloud. Self-hosted code hosts are an Enterprise option | Enterprise |
| CodeRabbit | Repositories you link by hand, or links inferred from imports, manifests and API usage on higher plans | CodeRabbit's cloud. Self-hosting is for Enterprise customers | Manual links on Essentials, automatic links on Team and above |
| Impact Gate | The OpenAPI 3 document at the base and head of the pull request, checked against consumer repositories you select | Impact Gate's service, as a GitHub App | No price published |

**Where they are ahead of Celmis.** Gitar's ties go beyond routes and imports to events, enum values and database columns, and Qodo's relationships cover services, data and pipelines. Both work on Azure DevOps, and CodeRabbit also on Bitbucket Data Center. Celmis records HTTP routes and packages only, in five languages, on GitHub, GitLab and Bitbucket Cloud. A change to a message schema or a database column is invisible to it.

**Where Celmis differs.** The consumers come from facts recorded before the pull request, not from a model reading files at review time, so the same pull request gets the same list every time, and a link is either proven by its host and path or marked weak. It runs on your own machine, so the other repositories never leave it. And the result can hold the merge through a commit status, `celmis/breaking-change`, which GitHub and Bitbucket can require.

Try them on the same pull request. The difference shows up fastest on a change that removes a route two other services still call.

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

## Sources

Read on 23 December 2026.

- Qodo cross-repo code review: https://docs.qodo.ai/governance/cross-repo-code-review.md
- Qodo pricing: https://www.qodo.ai/pricing/
- Gitar cross-repo analysis: https://www.sonarsource.com/products/gitar/features/cross-repo-analysis/
- Gitar plans: https://www.sonarsource.com/plans-and-pricing/gitar/
- CodeRabbit multi-repo analysis: https://docs.coderabbit.ai/knowledge-base/multi-repo-analysis.md
- CodeRabbit automatic repository linking: https://docs.coderabbit.ai/knowledge-base/automatic-repository-linking
- Impact Gate coverage and limits: https://impactgate.in/docs/coverage-and-limitations
