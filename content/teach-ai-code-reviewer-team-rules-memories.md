You teach Celmis your team's rules by writing memories: short sentences that are put in front of every agent reviewing a file the memory covers. You can also let it learn from dismissals, which starts in a mode that hides nothing. Neither needs a prompt edit.

## Two ways the reviewer improves

Memories are facts a person tells the reviewer, such as "amounts are integer cents, never floats" or "everything under `legacy/` is frozen". The rules library says what to enforce. A memory says what is true.

Learning is what the reviewer works out from how people react to its comments. This guide covers both, in that order. Noise filtering in general is in [reduce AI code review noise](/reduce-ai-code-review-noise/).

## Before you start

- Celmis installed and a repository connected. The [guide](/docs/guide/) covers it.
- A Celmis user with the editor, admin or owner role for the `/memories` page, or the right to comment on pull requests of the connected repository.
- `memories_enabled` is on in the built-in settings. If you turned it off, memories are neither read nor accepted.

## Write a memory

A memory is one sentence, up to 800 characters. Its scope follows from where you attach it.

| Attached to | Scope | Reaches |
|---|---|---|
| nothing | workspace | every repository in the workspace |
| a repository | repository | that repository |
| a repository and a path | directory | files under that path |

Each scope holds at most 200 memories. The prompt takes at most 3000 characters of them (`REVIEW_MEMORY_PROMPT_CHARS`), directory memories first, then repository, then workspace. A directory memory is told only for pull requests that touch it. Write few, specific sentences.

1. Open the `/memories` page, as an editor, admin or owner. Add the sentence and choose the repository and path if it is not workspace-wide. The page can preview what a review of a set of paths would be told.
2. Or write it in a pull request comment: `@celmis remember: amounts are integer cents, never floats`. This teaches the rule for that repository.
3. Add `--org` to make it workspace-wide, or `--dir=src/api` to limit it to a directory.
4. Run a review on a pull request that touches the area and read whether the finding wording reflects the rule.

## Who may teach

A memory is active at once only if a trusted person wrote it. That means a Celmis user with the editor, admin or owner role on the page or API, the owner of the provider token, or a name on `memory_trusted_commenters`.

A pull request commenter is a provider identity, not a Celmis user. For `@celmis remember:` only the token owner and the names in `memory_trusted_commenters` count. A workspace editor who is not the token owner must be listed there for their comments to be active at once.

Anything else waits as pending for approval on the page. So does every proposal made by the reviewer itself while `knowledge_approval` is on, which is the built-in. The documentation describes this as a second line of defence against text a stranger can put in a comment.

The reviewer proposes memories in two ways: from a correction in a reply to one of its findings, and from the "rules from history" job, which looks for rules several pull requests agree on. Both arrive pending.

## Settings

Each is inherited repository over workspace over built-in.

| Setting | Built-in | Meaning |
|---|---|---|
| `memories_enabled` | on | Memories are read into reviews and `remember` is accepted |
| `knowledge_approval` | on | Machine proposals wait for a person |
| `memory_trusted_commenters` | none | Extra people whose `remember` is active at once |

## Let dismissals teach it

Every verdict on a finding becomes a signal keyed to the finding's fingerprint (rule, file and title). It does not depend on the pull request or the line, so a dismissal on one pull request is found on the next. Signals come from a reply in the thread (a thumb, `@celmis dismiss`, "false positive", or free text), a thumb on the comment, a resolved thread, and the verdict on the reviews page. Thumb reactions are not available on Bitbucket.

Who may teach follows `command_permission`. A stranger's reply, thumb or resolved thread counts for nothing.

A later finding is left out when enough people dismissed it: one dismissal for an exact repeat, two distinct pairs of pull request and person otherwise. Signals fade with a 90-day half-life. A critical finding, or one proven by a rule that matched text, is never hidden.

The setting is `learning_suppression`. Its built-in value is `shadow`: every finding is still posted and the summary says how many would have been hidden. Judge that number for a few weeks, then switch to `on`. The [noise guide](/reduce-ai-code-review-noise/) covers the same step.

## Limits

- A memory shapes what the agents are told. It does not guarantee that a finding follows it.
- The 3000-character budget means a long list is cut. The broadest and oldest memories are the ones left out.
- Learning needs repeated dismissals, so a rare false positive is not filtered.
- `learning_excluded_reviewers` lists people whose feedback teaches nothing, such as a bot or a lead who dismisses everything.

## Troubleshooting

**My `remember:` comment did nothing.** The commenter may not be trusted, so it is pending. Approve it on `/memories`, or add the name to `memory_trusted_commenters`.

**Nothing is being filtered.** `shadow` is the default and hides nothing. Check the review summary for the count.

**The comment is read as a question.** A command counts only when nothing but recognised flags follows it on the line. Quoted lines and code are never read as commands. See [PR review commands](/pr-review-commands/).
