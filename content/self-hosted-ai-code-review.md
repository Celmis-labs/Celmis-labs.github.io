**Self-hosted AI code review means the reviewer, its index of your code and its storage run on a machine you control, and the only thing that leaves is the call to a model you chose.** Celmis does this as one `docker compose` installation on one machine, with your own model provider or a local model server behind it. It is free for five people, AGPL-3.0 at the core, and it has no hosted edition at all.

## What "self-hosted" has to mean

A review bot reads private code. With a hosted product the diff, and often a copy of the repository, sits on the vendor's servers. With a self-hosted one three things stay with you:

- the process that reads the pull request,
- the index it builds of your repositories,
- the database that keeps findings, settings and the audit log.

In Celmis the outbound calls go to services the operator configures, such as the model provider and the code host. The dependency audit also queries public package registries and the OSV database. There is no telemetry, and a licence is a signed token checked offline at start-up. If the model and the code host are also servers of yours and the outbound allowlist is emptied, nothing leaves. That setup is covered in [AI code review with local models](/ai-code-review-local-models/).

## Seven things to check before you choose one

This is the list we would use on any product, ours included.

1. **Is self-hosting sold to a team of your size?** Several vendors offer it only as an enterprise option. Our [comparison page](/compare/) read nine pricing pages on 20 December 2026. Two published a self-hosted price.
2. **Whose model keys does it use?** A self-hosted edition that still calls the vendor's account is half self-hosted. Celmis uses your key, and adds nothing to that bill.
3. **Does it still need the vendor's service to start?** Ask about licence checks and access keys. A Celmis licence is verified on your machine and works in a closed network.
4. **What does it read besides the diff?** A reviewer that sees only the diff cannot know who else depends on the changed code.
5. **How does it stay quiet?** Look for a severity floor and a per-review cap on comments. A tool that comments on everything gets muted.
6. **Can it approve or merge on its own?** Know the defaults before it has a token with write access.
7. **Is there a public measurement?** A benchmark position, with the method, is worth more than a claim.

## Install

You need Docker 24 or newer with Compose v2 and about 4 GB of free RAM. Postgres and Qdrant are bundled.

```bash
git clone https://github.com/Celmis-labs/Celmis.git celmis
cd celmis
./scripts/init-env.sh
docker compose --env-file .env up -d
docker compose ps
```

`init-env.sh` writes `.env` and fills every secret. It is idempotent, so running it again after a pull fills only the new blanks. The first boot pulls six images and applies migrations, and `docker compose ps` shows when the services are healthy.

Open `http://localhost`. Nothing is compiled on your machine. The three Celmis images are pulled for `linux/amd64` and `linux/arm64`. On a clean server this took 197 seconds from `git clone` to six healthy services. The full walk-through is in the [quick start](/docs/guide/#quick-start).

## From a running stack to the first review

1. Under **Settings, LLM Setup**, paste one provider key. It is encrypted before it reaches the database.
2. Under **Connections**, add a GitHub, GitLab or Bitbucket token. Use a machine account. A personal token reaches every repository you can see.
3. Under **Repositories, Add**, pick repositories or paste a clone URL. Indexing is queued and shown on the same page.
4. Turn on auto-review for a repository. It finds new pull requests by polling, so a webhook is optional. Installing one from the Repositories page makes review instant. Automatic install needs `PUBLIC_BASE_URL` set in `.env`. Without it you add the webhook by hand with the values the page shows.

Before the reviewer comments in public, run it without posting:

```bash
docker compose exec api analyzer review <provider>:<repo>#<pr>
```

`--post` publishes. The documented rollout advice is to dry-run a handful of pull requests, count the findings you would act on, and only then let it comment. The steps are in the [guide](/docs/guide/#connect-a-repository).

## What Celmis reads beyond the diff

Indexing builds a symbol graph with tree-sitter and no model. It also records, per repository, the HTTP routes it serves and calls and the packages it publishes and imports. This works for Python, TypeScript and JavaScript, Go and Java.

When a pull request removes a route or a function, removes a parameter or makes one required, or changes a route's method or path, the review names the consumers in the workspace's other repositories, with file and line. Only strong links raise severity. A repository without these facts is reported as not checked, never as safe.

These are links through contracts. They are not a graph of every function call across repositories.

## The number we publish

Celmis ranked 17th of 50 on the Martian Code Review Bench offline set, under all three judges. The run used `gemini-3.6-flash` and cost $0.118 per pull request. It was measured before the 2.3 and 3.x review changes and has not been re-run.

That position is not flattering and it stays on the site. The set is isolated single-repository pull requests, so the cross-repository checks above contributed nothing to it. The table, and an audit of every finding scored false, are in [Results](/docs/guide/#results).

## What it does not do

- It has no cloud edition. If your code may leave your network, a hosted product is simpler to run.
- It does not merge. It opens pull requests and posts reviews. People merge.
- It does not approve by default. A review approves a clean pull request only when the repository turns on `approve_when_clean`.
- It is not a cluster product. The documented deployment is one machine under `docker compose`.
- It does not come with a model. You pay your provider, or run your own server.
- It does not promise response times. Support is best effort by email.

## Questions

### What does self-hosted AI code review cost?

Celmis is free for up to five people. Above that, Team is $15 per seat a month for 6 to 50 seats and Business is $29 for 6 to 200, billed yearly, and model usage is extra. See [pricing](/pricing/).

### Does the code leave our network?

Only as far as the model you configure. With a hosted provider the diff goes to that provider, and with a local model server it goes nowhere.

### Which code hosts does it work with?

GitHub, GitLab including a self-managed instance, and Bitbucket. It reads repositories with a token and posts reviews to pull and merge requests.

### Can coding agents use the same index?

Yes, over one MCP endpoint under the same access rules as the web app. The [MCP page](/mcp/) lists the clients and tools.
