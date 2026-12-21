**Celmis can review code in a network with no internet access, because the model and embedding servers it sends code to can be servers inside your network.** It sends no telemetry, and a licence is checked offline. There is no single air-gapped install guide yet: the pieces are documented separately, and this page puts them in one place and marks what is not documented.

## What leaves the machine by default

A default install is self-hosted but not offline. Two kinds of call carry your code out:

- **Chat and review** call the hosted provider whose key you pasted.
- **Embeddings** default to `EMBEDDING_PROVIDER=gemini`. Indexing sends source code to the embedding server, so with the default that server is Google's.

Dependency checks also call OSV and the package registries. When a pull request changes dependencies, the review checks them against OSV, and offline that check is reported as failed. Everything else stays on the machine. The symbol graph is built with tree-sitter and no model. Postgres and Qdrant are bundled containers. The audit log is a local file.

So an air-gapped install is a default install with both kinds of call pointed inward.

## What needs no network at all

- **The licence.** It is a signed token verified on your machine at start-up. Up to five people need no licence.
- **Telemetry.** There is none.
- **Access control, the audit trail and the GDPR export.** They are in the free core and run inside the installation.
- **The MCP endpoint.** Coding agents connect to your own server's `/mcp/` address, not to a cloud service. See the [MCP page](/mcp/).
- **Checking an evidence pack.** `celmis verify` recomputes the hashes offline, on a machine that has never run Celmis.

## What you have to bring inside

**Six images.** The stack pulls three Celmis images from the registry in `CELMIS_REGISTRY` at the tag in `CELMIS_TAG`:

```bash
CELMIS_REGISTRY=ghcr.io/celmis-labs
CELMIS_TAG=latest
```

The configuration file says to change `CELMIS_REGISTRY` if you host your own copies. That is the documented hook for an internal registry. The compose file also names three third-party images directly: `postgres:17-alpine`, `qdrant/qdrant:latest` and `caddy:2-alpine`. The documentation does not describe a mirror variable for those, or a procedure for moving images across an air gap.

**The repository.** The compose file and the scripts come from a clone:

```bash
git clone https://github.com/Celmis-labs/Celmis.git celmis && cd celmis
./scripts/init-env.sh              # writes .env and fills every secret
docker compose --env-file .env up -d
```

Inside a closed network the clone has to come from your own mirror of that repository.

**A model server and its weights.** Chat, review and the planning agent take a base URL in the web app. The steps are in [AI code review with local models](/ai-code-review-local-models/).

**An embedding server.** The operator sets it in `.env`:

```bash
EMBEDDING_PROVIDER=openai_compatible
EMBEDDING_BASE_URL=http://127.0.0.1:11434/v1
EMBEDDING_MODEL=nomic-embed-text
EMBEDDING_DIMENSIONS=768
EGRESS_ALLOW_PRIVATE_NETWORK=1
```

**A code host the server can reach.** For a closed network the documented case is a self-managed GitLab, with its host listed in `GITLAB_ALLOWED_HOSTS`. See [self-managed GitLab](/ai-code-review-gitlab-self-managed/). The documentation names no GitHub Enterprise Server or Bitbucket Data Center setup.

## The egress policy, and why it helps here

Celmis has its own outbound filter, and it treats the internet and your LAN as two separate questions.

The first is an allowlist of public hosts. The second is whether the server may open a connection to an address that never leaves the network. That second one is `EGRESS_ALLOW_PRIVATE_NETWORK`, off by default. The code comments state the consequence directly: an air-gapped install can run with the public allowlist empty, because the embedding server is reachable without being on the internet.

Three details matter in a closed network:

- **Link-local addresses stay refused** even with the switch on. That includes the cloud metadata address `169.254.169.254`.
- **Other internal services have their own lists.** `GITLAB_ALLOWED_HOSTS` covers GitLab, `JIRA_ALLOWED_HOSTS` a self-hosted Jira, `LITELLM_PROXY_ALLOWED_HOSTS` a company LiteLLM proxy, and `CELMIS_TENANT_URL_ALLOWED_HOSTS` a chat or MCP server on the LAN. `EGRESS_ALLOW_PRIVATE_NETWORK` does not apply to those.
- **A DNS lookup is a packet.** If the model server's name is resolved by a resolver outside the box, the query leaves even though the connection does not. The source says a genuinely air-gapped install should configure a literal IP or a container-internal name.

A private certificate authority on GitLab is handled with `GITLAB_CA_BUNDLE`. There is no option to disable certificate verification.

## What does not work offline

- **Fix from here.** It runs an embedded Claude Code session on your own Anthropic API key, so it needs to reach Anthropic. No local-model path is documented for it.
- **Slack, Discord and Google Chat channels.** They must use those providers' own hosts. A plain webhook to a host you list in `CELMIS_TENANT_URL_ALLOWED_HOSTS` still works.
- **Google sign-in.** Email and password sign-in needs nothing external.
- **Jira Cloud context.** A Jira Data Center host can be listed instead.
- **Cloud code hosts.** GitHub.com and Bitbucket Cloud are on the internet by definition.
- **Email.** Invites and digests are not sent without SMTP. The product works without it, and invite links can be copied by hand.

## What it does not do

- **It does not document the dependency audit offline.** The audit uses native auditors where installed and OSV everywhere else. Whether it runs against an offline copy of the vulnerability data is not documented, so assume the audit needs network access until that is written down.
- **It does not document offline upgrades.** A new release means new images in your registry and a new `CELMIS_TAG`. The steps for a closed network are not written.
- **It does not claim compliance.** No document says the product is certified for any classified or regulated environment.
- **It does not promise review quality on a local model.** The public benchmark, 17th of 50 on the Martian Code Review Bench offline set, was run on a hosted model.
- **It does not merge or deploy.** It posts reviews and opens pull requests. People merge.

## Questions

### Does Celmis phone home?

No. There is no telemetry, and the licence check is a signature verified locally at start-up.

### Can I install it from an internal registry?

For the three Celmis images, yes, by setting `CELMIS_REGISTRY` and `CELMIS_TAG`. For the Postgres, Qdrant and Caddy images the compose file names public images, and mirroring them is not documented.

### Is the model the only thing that sees my code?

The model and the embedding server both receive code. In an air-gapped install both are servers of yours, set through the base URL in the web app and the `EMBEDDING_*` variables.

### Do we need a licence for an offline install?

Not for up to five people. Above that a licence key is pasted into the admin page or set in `CELMIS_LICENSE_KEY`, and it is never checked over the network. Plans are on the [pricing page](/pricing/), and install details are in the [guide](/docs/guide/#configuration).
