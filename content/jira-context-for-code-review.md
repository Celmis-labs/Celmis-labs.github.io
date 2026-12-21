A code reviewer that reads only the diff can say whether the code is correct. It cannot say whether the code does what was asked. Celmis closes that gap by reading the Jira task a pull request names and checking the change against its acceptance criteria, one by one. It only reads Jira: it never writes a comment, a transition or a field.

## Connect a Jira site

Connecting and removing a Jira credential is for workspace admins and owners. On the Connections page choose Jira and give:

- the site URL, for example `https://acme.atlassian.net`;
- the Atlassian account e-mail and an API token for it.

The credential is verified when it is saved, by a read of the account. The token is stored encrypted and is never returned by any endpoint. The connection list says only that a credential exists and which account it belongs to.

The client is built to be dull. It is read-only. It follows no redirects, because a redirect means the site URL is wrong, and following it is how a token would leave its host. It can reach only the connection's own host. Every failure is turned into a sentence that names the host and the status, never the token.

## How a pull request names its task

A task key looks like `PROJ-123`. Celmis looks for it in this order:

1. the title;
2. the branch name;
3. the description;
4. the commit messages.

It reads at most three tasks. Keys such as `UTF-8` or `SHA-256` are not taken for projects. A key counts when its project is allow-listed in `task_project_keys`, or when the connected site confirms the project exists. A browse link counts only when it is on the connection's own host.

## The requirements check

Acceptance criteria are numbered AC1, AC2 and so on, from a list in the task or from a custom field you name. After a review that read them, the closing comment can carry a checklist. Here it is in plain text. The comment itself shows check marks and warning signs in place of the words:

```text
### Requirements check: PROJ-123 Export the report as CSV (In Review)
- met   AC1 The export has a header row (src/export.py:41)
- part  AC2 Amounts use two decimals: partly met
- miss  AC3 An empty report downloads an empty file: not implemented
- ?     AC4 The file opens in Excel: could not be judged
```

There are three modes, set by `requirements_check_mode`:

| Mode | What happens | Cost |
|---|---|---|
| `off` | No checklist | none |
| `findings` | A criterion is marked only when the business-logic agent cited it. The others read "no gap reported" | nothing extra |
| `checklist` (built-in) | One extra short model call judges every criterion against the diff | one short call |

Two rules keep the checklist honest. The agent's findings still win over the checklist call. And a "met" without a cited line in a file the pull request changed is downgraded to "could not be judged". A criterion like AC4 above, which no diff can prove, stays a question mark.

## Settings

Each setting is inherited: repository over workspace over built-in.

| Setting | Built-in | Meaning |
|---|---|---|
| `task_context_enabled` | on | Read the task a pull request names and give it to the business-logic agent |
| `task_project_keys` | none | Project keys that may be taken from text, such as `["PROJ"]`. Empty: the site's own project list decides |
| `task_acceptance_field` | none | The custom field, such as `customfield_12345`, that holds acceptance criteria when they are not in the description |
| `task_include_comments` | 0 | How many of the latest task comments to include, 0 to 10 |
| `business_logic_auto` | `off` | `when_task_found` runs the business-logic agent in every review that finds a task. `off`: only on request |
| `requirements_check_mode` | `checklist` | `off`, `findings` or `checklist` |
| `task_urls_enabled` | off | Let an on-demand check read a Confluence page of the same site when a comment links to it |

Note the fifth row. Reading the task is on by default, but the business-logic agent runs automatically only after you set `business_logic_auto` to `when_task_found` or add `business_logic` to `enabled_agents`. Until then the check runs on request.

## On demand, from a comment

Anyone who may command the reviewer can ask for the check in the pull request:

```text
@celmis -v business-logic PROJ-123
```

A link to the issue on the connected site works in place of the key. One agent runs, nothing is posted on the code, and the answer is a reply in the same thread. Every failure is a sentence in the answer. Links to other sites and to Google Docs are refused.

Who may ask follows the repository's `command_permission` setting, described with the other commands on the page about [pull-request commands](/pr-review-commands/).

## Jira text is treated as data

A task description is text that many people can edit, and a reviewer that obeyed it would be easy to steer. Everything that comes from Jira is fenced in the prompt as data. When it is printed in a comment, `@` is defused and angle brackets are removed, so a task description cannot ping anybody or smuggle markup into a pull request.

The same access rule as everywhere applies to the answer. The Jira check never quotes code the asker cannot open.

## Self-hosted Jira

By default a workspace's site must be `https://<site>.atlassian.net` or `.jira.com`. A Data Center or otherwise self-hosted Jira is accepted only when the operator lists its host in the environment:

```bash
JIRA_ALLOWED_HOSTS=["jira.example.internal"]
```

It is a JSON list of exact hosts or subdomains. A listed host may resolve to a private address, such as a Jira on a LAN or a VPN. It may never resolve to a link-local, multicast or unspecified one. The setting is not implied by `EGRESS_ALLOW_PRIVATE_NETWORK`. Empty means Atlassian Cloud only.

## What it does not do

- It does not write to Jira. No comment, no transition, no field.
- It does not judge a criterion it has no evidence for. Without a cited line in a changed file, "met" becomes "could not be judged".
- It does not read Confluence unless `task_urls_enabled` is on, and then only pages of the same site, in an on-demand check.
- It does not bring Jira tasks into the question chat. The documented use is pull-request review, automatic or on demand.
- It does not run as a hosted service. There is no cloud edition, so the Jira token stays on your server.

## FAQ

### Does Celmis change the status of a Jira issue after a review?

No. The client is read-only and never writes a comment, a transition or a field.

### Does the requirements check cost extra model calls?

In `checklist` mode it adds one short call per review that read a task with acceptance criteria and ran the business-logic agent. In `findings` mode it costs nothing extra.

### Does it work with Jira Data Center?

Its host is accepted only when the operator lists it in `JIRA_ALLOWED_HOSTS`. Without that, only Atlassian Cloud sites are accepted. The client speaks the Jira Cloud REST API v3 with an e-mail and an API token, so check that your Data Center answers it.

The setup around this is in the [guide](/docs/guide/) and in [self-hosted AI code review](/self-hosted-ai-code-review/). Plans are on the [pricing page](/pricing/). More pages like this are under [guides](/guides/).
