An AI code reviewer gets quieter in three places: before the model runs, by giving it the code it needs; after it runs, by filters that are code and not prompt text; and at the pull request, by a severity floor and a cap. Celmis has a setting for each, and a published audit of 79 findings a benchmark scored false shows which of them matter. This page lists the settings in the order worth trying.

## Start with a dry run and a count

Run the reviewer on a handful of real pull requests without posting:

```bash
docker compose exec api analyzer review <provider>:<repo>#<pr>
```

`--post` publishes, so leave it off. Read each finding against the code and sort it into three piles: useful (you would act on it), noise (true but trivial), wrong. The documented rule for what to do next is short:

- one rule produces most of the noise: suppress that rule for the repository;
- one agent does: disable that agent;
- a project convention is missed: teach it with `@celmis remember: <rule>`.

## The deterministic prefilter

Every review passes a prefilter that uses no model. It runs in a fixed order:

1. a rule deny-list;
2. exact deduplication by file, line and rule, for the case where several agents hit one line;
3. clustering of near-duplicates by file and rule, so one defect repeated down a file becomes one finding that lists every line;
4. the same across files at a stricter threshold;
5. a confidence floor;
6. a severity sort, because the cap below cuts from the end of the list.

The deny-list ships with six categories, each under two rule prefixes:

```text
tests.no-coverage      defect.no-coverage
quality.todo           defect.todo
quality.typing         defect.typing
quality.duplication    defect.duplication
quality.maintainability defect.maintainability
quality.magic_numbers  defect.magic_numbers
```

On a 14 pull request slice of the benchmark these categories produced six or seven false positives and not one true positive.

A repository policy can replace the whole set, and an empty list hides nothing. For the whole installation the variable is `REVIEW_SUPPRESSED_RULES`, a JSON list.

## The severity floor and the cap

Two settings decide what reaches the pull request. Both are inherited: a repository value wins over the workspace default, which wins over the built-in.

| Setting | Built-in | Effect |
|---|---|---|
| `comment_min_severity` | `info` | Findings below it are kept for the web app and never reach the pull request |
| `max_inline_comments` | 20 | Inline comments per review, from 1 to 100 |

The floor applies to everything a person sees. Since release 3.1.1 a hidden finding is left out of the inline comments and also out of the counts, the breakdown, the verdict and the description. Before that, a review could say "1 warning" above a diff with nothing to read. The bug is described in [a review that says nothing when there is nothing to say](/writing/a-review-that-says-nothing-when-there-is-nothing-to-say/).

## Fewer reviews, fewer files

Some noise is a review that should not have run.

- `ignore_globs` lists files that are never reviewed.
- `ignored_title_keywords` skips a pull request whose title contains a word such as `WIP` or `[skip review]`.
- `run_on_drafts` is off, so drafts are not reviewed.
- `review_cadence` set to `auto_pause` pauses automatic reviews when a pull request gets 3 pushes within 15 minutes. The third push is not reviewed. `@celmis start-review` resumes.

## Let the team's reactions filter

A reply such as "false positive" or "by design" in a finding's thread, a thumb, or `@celmis dismiss` becomes a signal. A later finding is left out when enough people dismissed the same thing: one dismissal for an exact repeat, two distinct pairs of pull request and person otherwise. A critical finding is never hidden this way.

The setting is `learning_suppression`, and its built-in value is `shadow`. In shadow mode every finding is still posted and the summary reports how many the filter would have hidden. Leave it there for a few weeks, then switch it to `on`.

## The optional model veto

There is also a second model call that judges findings, `REVIEW_VERIFIER_ENABLED`. It is off by default, and the reason is a measurement. On the same 14 pull request slice, an earlier version of the veto raised precision from 43.6% to 62.5% and cut recall from 45.3% to 18.9%. It deleted true positives.

The veto was rebuilt. It now sees repository evidence for each finding, the file around the line and grep hits for the symbols named, and it drops a finding only when that evidence refutes it, with a one-line reason. The source says plainly that this version has not been re-run on the benchmark. It is switched on per repository.

## What the audit of 79 false positives found

On the Martian Code Review Bench offline set one judge scored 79 Celmis findings as false positives. Each was opened in the source at the reviewed commit. Thirty-three are real defects the gold set does not contain, 38 are genuinely wrong, and 8 could not be settled.

Twenty-four of the 38 wrong findings share four causes:

| Cause | Count |
|---|---|
| The named method exists and does the opposite of what the claim assumes | 11 |
| The identifier is declared in the same file, outside the excerpt shown | 7 |
| The reasoning starts from a state that cannot occur | 4 |
| The construct named is not in the file | 2 |

None of the four is cured by a stricter severity floor. All four are about what the model was shown. The second is the one more context addresses directly, and `REVIEW_CODE_CONTEXT_ENABLED` (on by default) gives the defect agent the enclosing function of each hunk, call sites and same-file callees.

The practical lesson: a floor hides wrong findings, context prevents them. Read [the full audit](/writing/auditing-79-false-positives/) before deciding where your own noise comes from.

## What it does not do

- It does not promise a false-positive rate. The measured precision on the benchmark was 48.0% under the audited judge, and it has not been re-measured since the 3.x changes.
- It does not let the learned filter hide a critical finding, or one proven by a rule that matched text.
- It does not approve on its own. A review approves a clean pull request only when the repository turns on `approve_when_clean`.

## FAQ

### What is the fastest way to make the reviewer quieter?

Raise `comment_min_severity` for the repository and lower `max_inline_comments`. Both take effect on the next review and neither discards the stored findings.

### Can I turn off one category of comments?

Yes. Put its rule id in the repository's suppressed rules, or disable the agent that produces it. The rule id is in the footer of every inline comment.

### Should I enable the model veto?

Only after a dry run shows wrong findings that survive the prefilter. It costs one more model call per review and its effect on precision has not been measured in its current form.

Every setting is in the [guide](/docs/guide/), the wider setup in [self-hosted AI code review](/self-hosted-ai-code-review/), and model choice in [AI code review with local models](/ai-code-review-local-models/). The [comparison](/compare/) and [pricing](/pricing/) pages cover cost. More pages like this are under [guides](/guides/).
