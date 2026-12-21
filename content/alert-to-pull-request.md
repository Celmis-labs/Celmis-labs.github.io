Celmis turns a monitoring alert into a fix pull request in four steps: your monitoring posts the alert to a webhook, Celmis routes it to the team's chat with the repository attached, a person presses Fix from here, and an embedded Claude Code session edits the code while the runner opens the pull request. Detection stays with your monitoring and the merge stays with a person. Everything in between runs inside your own installation.

## What sends the alert

Celmis does not watch your services. Grafana, or whatever you already run, does that. Celmis starts from the alert.

Each workspace has an ingest address and a token. An administrator creates the token, and can rotate it. Grafana's unified alerting webhook is parsed as it is. Anything else that can POST JSON can send a generic alert.

## A worked example: one alert in

The token goes in a header:

```text
POST /webhook/alerts
X-Celmis-Ingest-Token: {workspace_id}.{secret}

{"title": "checkout: unhandled exception in settle()",
 "body": "...",
 "severity": "critical",
 "repo": "owner/name"}
```

The endpoint answers `202` with a small body:

```json
{"ok": true, "created": 1}
```

`Authorization: Bearer` works in place of the custom header. An older form with the token in the URL path still works, but a secret in a path ends up in access logs, so the header is the one to configure.

The four severities are `info`, `warning`, `error` and `critical`. Any other word becomes `warning`. For a Grafana alert the repository is read from the `repo` label, or from `service` if there is no `repo`.

## What Celmis does with it

**It redacts first.** An alert body is text from another system about a failure, which is where a connection string or a token tends to appear. The title and the body pass the secret redactor before the alert is stored, sent to chat or put in a model prompt. If the redactor fails, the alert still arrives, with the body withheld.

**It stores the alert.** The alerts page lists the 50 most recent alerts the workspace received, so one that nobody acted on stays visible. Alerts are kept for 90 days by default.

**It sends it to chat.** The alert goes out to the channels the workspace has bound: Slack, Discord, Google Chat or a plain webhook. A binding is a channel, an event and a minimum severity, and it routes by the repository the alert names. Without a binding the channel stays silent.

**It tells a recovery from an outage.** Grafana sends the same labels when an alert resolves as when it fires. Celmis reads the status. A resolved alert arrives with `Resolved:` in its title and severity `info`, so it cannot be mistaken for a new incident.

Dispatch happens after the `202`, so a slow chat webhook does not make the monitoring system retry and duplicate the alert.

## From the alert to the pull request

1. You open the alert, from chat or from the alerts page. A phone is enough.
2. You press **Fix from here**. The session opens already holding the alert. It is not an empty chat.
3. An embedded Claude Code session edits a checkout inside the installation, in a workspace isolated per session. Its output streams, and a reconnect picks up where it left off.
4. When the work is done, or when you press **Finish & push**, the runner commits, pushes a branch and opens the pull request. It never pushes to the default branch.

The session runs on your own Anthropic API key. You paste the key on the agent page, where it is stored encrypted. Usage is billed by Anthropic to the key's owner. There is no key to buy from Celmis.

What the session may do is decided by the runner, not by the prompt:

- `Bash`, `WebFetch`, `WebSearch` and notebook editing are disallowed for the agent.
- Commands run through a sandbox container, a separate service with its own uid and a read-only root filesystem.
- The agent never commits and never pushes. Git is the runner's job.

A session that edits a repository at night from a phone must be reconstructable later. The audit trail records who did what, to which repository and when.

## The measured timings and their caveats

The sources give two numbers. Both need their context.

**220 seconds** from Start session to an open pull request, in five turns. This was measured once, and it was measured on a dependency finding, not on a production alert: `lodash 4.17.11` with a known vulnerability. The change was one line in `package.json`. The first attempt at that run hit a weekly account limit at the provider and paused. A second key finished it. No timing is published for a fix that starts from a production alert.

**197 seconds** from `git clone` to six healthy services on a clean server. This is the install time. It says nothing about fixing.

Celmis also does not yet track whether its own fix pull requests were merged without edits.

## The human steps

Two steps belong to people by design.

A person starts the session. An alert on its own does not launch an agent against your code.

A person reviews and merges. The output of the flow is an open pull request on a branch of its own.

## What it does not do

- It does not detect incidents. It ingests no logs of its own and starts from the alert your monitoring sent.
- It does not start a fix without a person pressing the button.
- It does not merge and it does not deploy. It opens a pull request.
- It does not bundle a model for fixing. The session uses the operator's own Anthropic API key.
- It does not run in a vendor's cloud. There is no hosted edition, and the work happens on the machine you run under `docker compose`.
- It does not lose work when the provider says stop. A provider limit pauses the session, which stays resumable for fourteen days.
- It does not promise the fix is right. The pull request is a proposal for review.

## FAQ

### Which monitoring tools can send alerts to Celmis?

Grafana's unified alerting webhook is parsed as it is. Any other system that can POST JSON with a title, body, severity and repository works too.

### Is the fix fully automatic?

No. Routing the alert to chat is automatic. Starting the session and merging the pull request are done by a person.

### How does Celmis know which repository an alert belongs to?

The alert names it, in the `repo` field or in the Grafana labels `repo` or `service`. For a stack trace from a known repository, the MCP tool `route_incident` answers which owner it belongs to.

### What does it cost to run?

Fixes are in every plan, including the free one for five people. Model usage goes to your own provider, and licence prices are on the [pricing page](/pricing/).

Setup steps are in the [guide](/docs/guide/). The same session starts from a dependency finding, described on the [SBOM and dependency audit page](/self-hosted-sbom-dependency-audit/).
