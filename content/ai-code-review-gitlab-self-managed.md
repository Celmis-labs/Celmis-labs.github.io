**Celmis reviews merge requests on a self-managed GitLab: you save the instance address and a token, it installs a project webhook, and findings arrive as inline comments on the merge request.** Celmis itself runs on your own machine under `docker compose`, so a GitLab that never faces the internet can be reviewed by a server that sits next to it. The documentation says "self-hosted GitLab" and does not list editions or a minimum GitLab version.

## What you need on the GitLab side

A token and a role.

**The simple token.** In GitLab, open your avatar, Edit profile, Personal access tokens, and generate a legacy token with the `api` scope. `read_api` is not enough: it can read repositories but cannot post merge request comments.

**The narrow token.** A fine-grained token limited to chosen groups or projects also works. It needs User Read and Project Read on the User tab. To index and search code it also needs Project Read, Repository Read, Branch Read, Commit Read and Code Download on the chosen groups or projects. For reviews add Merge Request Read, Create, Update and Approve, Work Item Read and Create (merge request comments), Commit Status Create, and Webhook Create, Read and Delete. If GitLab later answers 403, a permission is missing.

**The role.** Installing the review webhook needs the Maintainer or Owner role on the project.

Create the token on a machine account. A personal token reaches every project that person can see.

## Point Celmis at your instance

Install Celmis first. The three commands are in the [quick start](/docs/guide/#quick-start). Then, in the web app:

1. Open **Connections**, choose GitLab, and fill in **GitLab URL**. Leave it empty for gitlab.com. For your own instance enter its address, for example `https://gitlab.example.com` or `https://example.com/gitlab`. It must start with `https://` and be the instance address, not a project link.
2. Paste the token and save. Celmis compares the token's scopes with what it needs and warns about missing ones.
3. Open **Repositories, Add** and pick projects, or paste a project URL such as `https://gitlab.example.com/group/project`.

The Celmis server connects to GitLab, not your browser. A GitLab reachable only inside an office or a VPN does not work from a cloud server unless a network route exists.

## Private addresses and private certificates

This part is specific to a GitLab on an internal network. By default the GitLab URL must be https and resolve to public addresses only. The operator relaxes that per host, in the server's `.env`:

```bash
GITLAB_ALLOWED_HOSTS=["gitlab.corp.internal"]
GITLAB_HTTP_ALLOWED_HOSTS=[]
GITLAB_CA_BUNDLE=/run/secrets/gitlab-ca.pem
```

- `GITLAB_ALLOWED_HOSTS` lists hosts that may resolve to private or loopback addresses. It is a JSON list and matches an exact host or a subdomain. Link-local addresses are never allowed.
- `GITLAB_HTTP_ALLOWED_HOSTS` lists hosts that may be reached over plain `http://`. The token then travels unencrypted, so prefer https.
- `GITLAB_CA_BUNDLE` is a PEM bundle of the private CA that signed the GitLab certificate, as a path inside the `api` container. Mount it read-only.

Only the server operator can set these. A workspace admin cannot. There is deliberately no option to switch certificate verification off, so an instance with a private certificate authority needs the bundle.

## The webhook

Celmis reviews when GitLab delivers a merge request event.

**Automatic.** Set `PUBLIC_BASE_URL` in `.env` to the address of your Celmis server. Then register a repository with auto-review, or press **Install webhook** on the Repositories page. Celmis creates the project hook itself, pointing at `$PUBLIC_BASE_URL/backend/webhook/<provider>/<workspace>`. Pressing Repair later updates that hook. It never creates a second one.

**By hand.** If `PUBLIC_BASE_URL` is unset or is localhost, the install is refused with instructions. In the GitLab project open Settings, Webhooks, Add new webhook. Paste the URL and the secret that Celmis shows into the "Secret token" field, and subscribe to "Merge request events" and "Comments". The secret is shown once and stored encrypted.

GitLab sends the secret in the `X-Gitlab-Token` header and Celmis compares it on every delivery. A delivery is bound to the workspace of the registered repository.

One more thing for a closed network: your GitLab must be able to reach the Celmis address. If Celmis sits on a private network, a GitLab admin may have to allow it under Admin, Settings, Network, Outbound requests.

## What happens on a merge request

Agents read the diff and post inline comments on the changed lines, each with the problem, the reason and the fix. A new push is reviewed from the last reviewed commit. Findings below the repository's comment level never reach the merge request.

The reviewer also answers in the thread. Comment events make these work:

```text
@celmis help
@celmis start-review
@celmis review --force
@celmis remember: <rule>
```

Anything else after `@celmis` is a question about the change, answered as a thread reply. A hook installed before comment commands existed is marked "needs repair" on the Repositories page, and one button re-subscribes it.

Where several projects are indexed in one workspace, the review also names consumers in other repositories when a merge request removes a route, a function or a parameter, makes a parameter required, or changes a route's method or path. That covers contracts, HTTP routes and packages, in Python, TypeScript and JavaScript, Go and Java. The settings are in the [review section of the guide](/docs/guide/#pull-request-review).

## What it does not do

- **No required check for breaking changes on GitLab.** The opt-in status `celmis/breaking-change` appears on the merge request, but GitLab has no branch rule that requires an arbitrary commit status. The review settings document says to treat it as advisory, unless you wire it into a pipeline or use an external status check, which is an Ultimate feature.
- **No approval by default.** The review approves a clean merge request only when the repository turns on `approve_when_clean`, and the token needs the Approve permission.
- **No merging.** Celmis opens merge requests for fixes and never merges them.
- **No review job in your pipeline.** Review is driven by the webhook, polling, the Review button, an `@celmis` comment or the CLI, not by a CI job.
- **No reach without a route.** Celmis does not tunnel into your network. The server must reach GitLab. For webhooks GitLab must also reach the server. Polling works without that.

## Questions

### Does it work with GitLab Community Edition?

The documentation covers self-hosted GitLab in general and names no edition. Everything on this page uses personal access tokens, project webhooks and merge request comments, and the one feature tied to a tier is the external status check.

### Can I review one merge request without a webhook?

Yes. Run `docker compose exec api analyzer review <provider> <repo> <pr>` on the server, and add `--post` to publish the comments.

### Where do the diffs go?

To the model provider you configured, and nowhere else. Point the review at a [local model server](/ai-code-review-local-models/) and they stay inside your network.

### What does it cost for a GitLab team?

Free for up to five people, then $15 or $29 per seat a month, billed yearly. The plans are on the [pricing page](/pricing/), and the [comparison](/compare/) sets them next to other self-hosted options.
