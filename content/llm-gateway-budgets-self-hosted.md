A self-hosted LLM gateway puts one exit door in front of every model provider, so applications hold a scoped virtual key and never the real provider key. Celmis ships an optional LiteLLM proxy for exactly that, and it also works behind a LiteLLM gateway your company already runs. One thing to know first: in Celmis the unit of isolation and of budget is the workspace, not an individual microservice.

## Two ways to use LiteLLM with Celmis

They are different features and they are easy to confuse.

| | Bundled gateway | Your own LiteLLM proxy |
|---|---|---|
| What it is | A LiteLLM container in the Celmis compose file | An existing company proxy that Celmis calls |
| Who sets it up | The operator, in the server's `.env` | A workspace admin, in Settings, LLM |
| Keys | Celmis creates a virtual key per workspace | You give Celmis a virtual key from your proxy |
| Budgets and logging | Celmis's own monthly cap | The gateway's own keys, budgets and logging |

If you already have one gateway for all your services with a budget per service, the second column is your case: Celmis becomes one more consumer with its own key and whatever budget you attach to that key.

## The bundled gateway: what the runbook sets up

It is off by default and stays off until you turn it on. Two switches control it, and they are independent on purpose:

| Switch | What it controls |
|---|---|
| `COMPOSE_PROFILES=gateway` | whether the container exists |
| `LITELLM_PROXY_URL=http://litellm:4000` | whether the API routes through it |

Set these values in `.env` on the server. A `.env` made by `scripts/init-env.sh` already has each of these lines, with both keys generated. Edit those lines in place, keep the generated keys, and do not add a second copy:

```dotenv
COMPOSE_PROFILES=gateway

# Proxy admin key. MUST start with "sk-".   echo "sk-$(openssl rand -hex 24)"
LITELLM_MASTER_KEY=sk-...

# Encrypts every provider key the proxy stores.   openssl rand -hex 32
LITELLM_SALT_KEY=...

LITELLM_DB=litellm
```

Leave `LITELLM_PROXY_URL` out on the first deploy. `.env.example` ships it set, so comment that line out in a `.env` made by `scripts/init-env.sh`. With only the profile set, the proxy runs and the app stays on direct provider calls. That is the recommended order, because you can prove the proxy works before any real traffic depends on it:

```bash
./scripts/verify_gateway.sh
```

With `GEMINI_API_KEY` set in `.env`, the script makes one real chat completion and one embeddings call through the proxy, checks that the virtual key is refused a deployment outside its allow-list, then deletes everything it made. Without that key it checks only the proxy's admin side. It exits non-zero if anything is wrong.

Then add `LITELLM_PROXY_URL=http://litellm:4000` and redeploy. From then on, the first model call of each workspace provisions that workspace on the proxy: a team, one deployment per surface and a scoped virtual key. Confirm it on a real workspace:

```bash
docker compose logs --tail=100 api | grep litellm_workspace_provisioned
```

The full procedure, with rollback and troubleshooting, is the [LiteLLM gateway runbook](/docs/litellm/).

## Keys: what changes when the gateway is on

Without the gateway, the app uses each workspace's provider key directly. With it, the app process no longer holds tenants' real provider keys on the call path. Each workspace gets a virtual key that can only reach that workspace's own deployments.

Three rules follow from where the real keys now live:

- Do not add a `ports:` mapping for the proxy. It stores every tenant's real provider key and must stay reachable only from inside the compose network.
- `LITELLM_SALT_KEY` is set once. It encrypts every provider credential the proxy stores. Change it or lose it, and every stored key becomes permanently unreadable.
- `LITELLM_MASTER_KEY` can be rotated. Virtual keys that were already minted keep working.

The proxy image is pinned to `ghcr.io/berriai/litellm-database:v1.96.0`, never `:latest`.

## Budgets: where the cap is

This is the section to read if you came for budgets. The bundled gateway is provisioned for isolation. The runbook sets up teams, deployments and scoped keys, and it describes no per-key budget on the proxy.

The budget is in Celmis itself, per workspace:

- Every model call writes one row to a spend ledger: chat answers, review agents and embeddings alike.
- A workspace can have a monthly cap in US dollars. No cap, or a cap of 0, means unlimited, and that is the default.
- Only a hard-stop budget refuses calls. Without hard stop, the workspace is only reported as over its alert threshold, which defaults to 80%.
- In `multi_tenant` mode, a budget that cannot be read refuses calls instead of silently removing the cap.

Spend is broken down by surface, so a batch documentation build does not read as chat. Surfaces named in the source include `qa`, `review`, `embeddings`, `vault` for documentation builds, `agent`, `deps`, `automation` and `pr_chat`. The breakdown is on the Usage page, for workspace owners and admins.

A review that meets an exhausted budget does not fail. It waits on a deferred list, nothing is posted to the pull request, and the workspace's notification channels get one `review_model_blocked` event.

Over MCP the same numbers come from `get_spend` and `get_budget`.

## Using a gateway you already run

A workspace admin adds an existing LiteLLM proxy as a provider in Settings, LLM. There is no environment fallback for it. The rules:

- the URL must be `https` and resolve to public addresses, with no redirects;
- it is saved only after `/v1/models` answers with that key;
- URL and key are stored encrypted, and model pickers list what the proxy serves.

A proxy on your LAN needs its host listed by the operator:

```dotenv
LITELLM_PROXY_ALLOWED_HOSTS=["litellm.corp.internal"]
```

## When the proxy misbehaves

The bundled gateway fails soft. Any refusal from the proxy is logged without a secret and reported as "no route", so the call falls back to the workspace's direct provider key. Provisioning is retried at most once a minute per workspace.

To stop routing, remove `LITELLM_PROXY_URL` and redeploy. The app is back on the direct path, and the proxy keeps running harmlessly.

## What it does not do

- It does not set a budget per microservice. Budgets are per workspace in Celmis, and per key in your own gateway if you configure that there.
- It does not serve your other applications. The bundled proxy is reachable only inside the Celmis compose network and has no exposed admin UI.
- It does not rotate `LITELLM_SALT_KEY`. Recovery from a lost salt is dropping the proxy database and saving every workspace's provider keys again.
- It does not run as a hosted service. There is no cloud edition.

## FAQ

### Do I need the gateway to use Celmis?

No. It is optional and off by default. Leave it off and provider keys are used directly.

### Can I give each team its own spending limit?

Yes, if each team is a workspace. Each workspace has its own monthly cap, and hard stop makes the cap refuse calls.

### Is the gateway a paid feature?

No. The licensed features are single sign-on, review analytics and making a repository share. Celmis is free for up to five people, and the paid plans are on the [pricing page](/pricing/).

Start with the [guide](/docs/guide/#quick-start) for the base install. For local models, see [AI code review with local models](/ai-code-review-local-models/) and [air-gapped AI code review](/air-gapped-ai-code-review/). More pages like this are under [guides](/guides/).
