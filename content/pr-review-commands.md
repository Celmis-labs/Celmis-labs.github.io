You talk to the Celmis reviewer by writing a comment in the pull request that starts with its handle, `@celmis`. Seven forms are documented: help, two ways to start a review, a forced review, a rule to remember, a check against a Jira task, and a plain question. They work the same on GitHub, GitLab and Bitbucket Cloud, as long as the repository's webhook delivers comment events.

## Every command

| Comment | What it does |
|---|---|
| `@celmis help` (or just `@celmis`) | Lists the commands |
| `@celmis start-review` | Reviews what is new since the last review, the whole pull request on the first one, and resumes a paused pull request |
| `@celmis review` | The same as `start-review` |
| `@celmis review --force` | Reads the whole pull request again, ignoring what was already reviewed |
| `@celmis remember: <rule>` | Teaches the reviewers a rule for this repository |
| `@celmis -v business-logic PROJ-123` | Checks the change against a Jira task, by key or by a link to it |
| `@celmis <anything else>` | A question about the change, answered in the same thread |

The handle can be changed with `REVIEW_BOT_HANDLE`. The `/` form of the handle, `/celmis` by default, is always accepted too.

A command word counts as a command only when nothing but recognised flags follows it on the line. So this is a question, not a review request:

```text
@celmis review this function for races
```

Fenced code, inline code and quoted lines are never read. A comment that quotes the help text does not run it.

## Flags worth knowing

**`review --force`** skips the draft, title and cadence gates, and also the target-branch gate and the "no new commits" check. It never skips the enabled switch, the size limit, or the check that the pull request has a diff to read. Forced reviews have a small hourly budget of their own.

**`remember:`** takes a scope:

```text
@celmis remember: money is integer cents
@celmis remember --dir=src/api: handlers are async
@celmis remember --org: every API is versioned
```

The flag goes before the colon. `--org` makes the rule workspace-wide. `--dir=src/api` limits it to a directory. `--dir` alone, written on a line of a file, takes that file's directory.

A rule is active at once only when a trusted person wrote it: the owner of the provider token, a Celmis user with an editor, admin or owner role, or a name on `memory_trusted_commenters`. Anything else is stored as pending and waits for approval on the Memories page. This is a defence against text a stranger can put in a comment.

There is no `@celmis pause` command. Pausing is a button on the pull-requests page, and `@celmis start-review` resumes.

## Questions

Text after the handle that is not a command word is answered by the model. The model sees the comment, the replies under it, the diff of the file the comment is anchored on (or a digest of the whole change for a comment elsewhere) and the team's memories.

The pull request's text and the code are fenced as untrusted data. The answer is cleaned before posting: no images, no raw HTML, no live @-mentions. A bare "thanks" is a reaction, not a model call.

Spend is booked under the `pr_chat` surface on the Usage page.

## Replies in a finding's thread

A reply under one of the reviewer's own comments is feedback first and a question second. These teach the reviewer:

- a thumb;
- `@celmis dismiss`;
- a short "false positive" or "by design", which are dismissals;
- "useful" or "good catch", which are confirmations.

A correction in longer words is read by one cheap model call. A question in that thread, with or without the handle, goes on to the chat.

How dismissals turn into a quieter reviewer is covered in [how to reduce AI code review noise](/reduce-ai-code-review-noise/).

## Differences between GitHub, GitLab and Bitbucket

The commands are identical. Three things differ.

**Webhook events.** Comment commands need comment events on top of the pull-request events:

| Provider | Events |
|---|---|
| GitHub | `issue_comment`, `pull_request_review_comment`, `pull_request_review_thread` |
| GitLab | Note events (`note_events`) |
| Bitbucket Cloud | `pullrequest:comment_created`, `pullrequest:comment_updated` |

**Where the answer lands.** The reply is a thread reply on GitHub and GitLab and a child comment on Bitbucket. A question in the main GitHub conversation gets a new comment that opens by quoting the asker's name.

**Thumbs.** A thumb reaction on a comment is read as feedback at the next review of the same pull request. This is not available on Bitbucket. A reply in the thread works everywhere.

A webhook installed by an earlier version does not deliver comments. The Repositories page marks it "needs repair", and one admin-only button re-subscribes all of them:

```text
POST /api/repos/webhooks/repair-outdated
```

## Who may command the reviewer

The setting is `command_permission`, inherited repository over workspace over built-in.

| Value | Who |
|---|---|
| `repo_access` (built-in) | On a private repository, whoever can comment. On a public one, an owner, member or collaborator, a person with write access, or a participant of the pull request |
| `participants` | The author, reviewers and assignees of the pull request only |
| `anyone` | Whoever can comment |

A provider that cannot tell never grants more than the participants rule does. The same rule decides whose thumbs-down and resolved threads count as feedback.

Two more switches sit next to it. `commands_enabled` off means the handle is ignored altogether. `chat_enabled` off means questions are not answered.

## Limits

Every command is recorded in a ledger. A redelivered or edited comment runs once. Two hourly limits apply:

| Environment variable | Default |
|---|---|
| `REVIEW_COMMAND_REPLIES_PER_PR_PER_HOUR` | 20 |
| `REVIEW_COMMANDS_PER_ACTOR_PER_HOUR` | 30 |

A refusal is announced once per window. A refused command from a stranger does not use up the pull request's budget.

## What it does not do

- It does not merge, close or rebase a pull request. No documented command does.
- It does not read commands inside code blocks, inline code or quoted lines.
- It does not answer itself. A comment with one of its markers is its own, and a comment from any bot account is ignored.
- It does not accept a stranger's `remember:` as an active rule. It waits as pending.
- It does not approve because somebody asked. A review approves a clean pull request only when the repository turns on `approve_when_clean`.
- It does not write to Jira. See [Jira context for code review](/jira-context-for-code-review/).

## FAQ

### What if `@celmis` is a real user on our GitHub?

Use the alias `/celmis`, which is always accepted, or set another handle with `REVIEW_BOT_HANDLE`.

### Why did my command do nothing?

The usual cause is a webhook without comment events, which the Repositories page marks "needs repair". The others are `commands_enabled` being off, the hourly limit, or a `command_permission` rule that excludes you.

### Does a question cost money?

Yes, one model call on your own provider, booked under `pr_chat`. A bare "thanks" costs nothing.

The settings behind these commands are in the [guide](/docs/guide/#talking-to-the-reviewer-and-what-it-learns). Host-specific setup is on the [GitLab](/ai-code-review-gitlab-self-managed/) and [Bitbucket](/ai-code-review-bitbucket/) pages, and the wider picture in [self-hosted AI code review](/self-hosted-ai-code-review/). More pages like this are under [guides](/guides/). Plans are on the [pricing page](/pricing/).
