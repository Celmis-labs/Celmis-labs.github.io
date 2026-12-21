**Celmis reviews pull requests on Bitbucket Cloud from a server you run yourself: it reads the repository with an Atlassian API token and posts inline comments, a summary and, if you allow it, an approval.** Bitbucket Cloud is the only Bitbucket flavour the documentation and the code name. Nothing documents support for Bitbucket Data Center or Server, so do not plan on it.

## Cloud, and only Cloud

The Bitbucket provider talks to `https://api.bitbucket.org/2.0`. The documents on pull request commands and review settings name "Bitbucket Cloud" and never Data Center or Server. There is no setting for a Data Center address, unlike GitLab, where a self-managed instance address is a field on the connection.

So the arrangement is mixed on purpose. Your repositories stay on bitbucket.org. The reviewer, its index and its database run on your machine under `docker compose`. Diffs go from that machine to the model provider you configured, and to nobody else.

## The token

Create it under Atlassian, Security, Create API token. Name it `celmis`. Workspace-scoped tokens are recommended. The scopes the Connections page asks for:

```text
read:user:bitbucket
read:workspace:bitbucket
read:repository:bitbucket
read:pullrequest:bitbucket
write:pullrequest:bitbucket
```

Optional scopes unlock two more things:

```text
write:repository:bitbucket      (Apply fix)
read:webhook:bitbucket          (Install webhook)
write:webhook:bitbucket         (Install webhook)
```

`write:pullrequest:bitbucket` is what posts comments, approves and requests changes. `read:user:bitbucket` looks optional and is not. Celmis uses it to recognise its own comments, so a re-run updates the summary and removes old inline comments instead of duplicating them. A token without it is flagged when you save.

## Connect it

1. Install Celmis. The commands are in the [quick start](/docs/guide/#quick-start).
2. Open **Connections** and choose Bitbucket.
3. Enter the workspace slug. You find it at `bitbucket.org/<workspace>/`.
4. Enter the Atlassian email, the one you log in to Bitbucket with, and paste the API token.
5. Save. Celmis compares the scopes Bitbucket reports with the ones it needs and warns about the missing ones.
6. Open **Repositories, Add**, pick the repositories and switch auto-review on.

Use a machine account for the token. A personal one reaches every repository that person can see.

## Polling first, webhook if you want it instant

Auto-review on Bitbucket works without any webhook, because Celmis polls. It polls GitHub and GitLab too, but on Bitbucket each repository is listed on its own, within a budget.

The background poller lists each repository's open pull requests updated since the last poll, filtered to the repository's target branches. Two settings control it:

```bash
CELMIS_BITBUCKET_POLL_INTERVAL=120
CELMIS_BITBUCKET_POLL_BUDGET=300
```

The interval is the minimum number of seconds between two listings of one repository. The budget is listings per hour for all repositories sharing one token, so with many repositories each is polled less often. The first poll after you switch auto-review on is a baseline. Pull requests already open are not swept. Only new pull requests and new commits are reviewed.

Polling matters for a server that cannot be reached from the internet. Bitbucket Cloud cannot deliver a webhook to a private address, and the poller does not need it to.

A webhook is optional and makes review instant. A repository with one installed is not polled. To have Celmis install it, set `PUBLIC_BASE_URL` in `.env` to a public address of your server and press **Install webhook** on the Repositories page. To add it by hand, open Repository settings, Webhooks, Add webhook in Bitbucket and paste the URL the page shows and the workspace's webhook secret from the Reviews page. These are the events Celmis subscribes to:

```text
pullrequest:created
pullrequest:updated
pullrequest:fulfilled
pullrequest:rejected
pullrequest:comment_created
pullrequest:comment_updated
pullrequest:approved
pullrequest:unapproved
repo:push
```

Bitbucket signs each delivery in `X-Hub-Signature`, an HMAC-SHA256 of the body with the shared secret, and Celmis verifies it. `repo:push` re-indexes the repository.

## What a review looks like on Bitbucket

Inline comments carry the problem, the reason and the fix. Bitbucket does not render raw HTML, so Celmis converts its formatting at the Bitbucket boundary and hides its own markers in the comment text. Fenced code stays as code.

The comment commands work as on the other hosts, once comment events are delivered:

```text
@celmis help
@celmis start-review
@celmis review --force
@celmis remember: <rule>
```

A question after `@celmis` is answered as a child comment under yours.

If you turn on `breaking_change_gate`, the review sets the commit status `celmis/breaking-change` on the pull request head. To make it required, use Repository settings, Branch restrictions, "Check last commit for at least 1 successful build". The review settings document says the token must also be allowed to write statuses. If it is not, the review says so and carries on.

The status fails when a contract change has strong consumers in other repositories of the workspace. Contracts here are HTTP routes and packages, in Python, TypeScript and JavaScript, Go and Java. The [guide](/docs/guide/#pull-request-review) describes what the review reads.

## What it does not do

- **No Data Center or Server.** Only Bitbucket Cloud is documented.
- **No instant review without a webhook.** Polling waits at least 120 seconds per repository by default, and longer when many repositories share one token.
- **No sweep of old pull requests.** The first poll is a baseline. Ask for a review of an existing pull request with the Review button, or with `@celmis review` when a webhook delivers comments.
- **No approval by default.** The review approves only when the repository turns on `approve_when_clean`.
- **No merging.** Celmis opens pull requests for fixes and never merges one.
- **No hosted edition.** You run the server. If you want nothing to operate, a cloud review product fits better.

## Questions

### Does Celmis support Bitbucket Data Center?

Not according to its documentation, which names Bitbucket Cloud only. If your code lives on a self-managed host, the documented option is [self-managed GitLab](/ai-code-review-gitlab-self-managed/).

### Does my server need a public address?

Not for review. Polling works from a private network, and only the optional webhook needs Bitbucket to reach your server.

### Can it use Bitbucket app passwords?

The Connections page asks for an Atlassian API token with the scopes above. One line of the review settings document still mentions an app password with Repositories Write for commit statuses, so treat the API token as the documented path.

### What does it cost?

Free for up to five people. Above that, Team is $15 and Business is $29 per seat a month, billed yearly, as listed on the [pricing page](/pricing/) and set against other products on the [comparison page](/compare/).
