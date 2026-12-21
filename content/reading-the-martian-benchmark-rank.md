Celmis ranks 17th of 50 on the offline set of the Martian Code Review Bench, under all three of Martian's judges. This is a self-reported result on a third-party benchmark. It was run and written up by the tool's author, and we know of no independent re-run. This page says what the number measures, what it leaves out and how to check it. For the other tools' rows, read Martian's own repository, as read on 21 December 2026: <https://github.com/withmartian/code-review-benchmark>. We quote none of them here.

## What the benchmark is

Martian runs two benchmarks. The offline one, which is the one used here, has 50 curated pull requests from five projects: Sentry (Python), Grafana (Go), Cal.com (TypeScript), Discourse (Ruby) and Keycloak (Java). It comes with 173 human-written golden comments, each with a severity and a category tag.

An LLM judge scores each tool. For every tool comment and golden comment it is asked whether the two describe the same underlying issue. Precision is the share of a tool's comments that match a golden. Recall is the share of goldens the tool found. Martian uses three judges: Claude Opus 4.5, GPT-5.2 and Claude Sonnet 4.5. The judge sees only the golden text and the tool's comment text. It does not see the code, so it measures agreement with the gold set, not whether a comment is true.

## Our result

Measured on 25 August 2026, with `gemini-3.6-flash` at temperature 0.1 and no reasoning tokens, on a build from before the repository's public history starts:

| Judge | F1 | Precision | Recall | Rank |
|---|---:|---:|---:|---:|
| claude-opus-4.5 | 47.5 | 52.4 | 43.4 | 17 of 50 |
| claude-sonnet-4.5 | 44.9 | 48.0 | 42.2 | 17 of 50 |
| gpt-5.2 | 42.7 | 46.0 | 39.9 | 17 of 50 |

F1 moves 4.8 points between judges. The rank does not move. Martian's README says that the top five tools are identical across all three judges and that most tools vary by at most two places.

A stable rank shows that the judges agree with each other about where we sit. It does not show that the judges are right. Each F1 value is a property of its judge.

The rank is among the 49 other tools in Martian's published rows, plus our own row. We took Martian's rows as published and re-scored nobody. Rebuilt against Martian's repository as of 18 December 2026, the place is the same: 17 of 50 under each judge.

## What it cost

The whole run cost $5.88 in model charges, which is $0.118 a pull request. The figure comes from Celmis's own spend table and is published as `cost.json` next to the results. The run produced 153 findings, 3.06 a pull request: 114 defect, 27 security, 6 contract and 6 structural.

That is one run on one model at the provider's prices of the time. It is not a price. Celmis itself is priced by seat on the [pricing page](/pricing/), and model charges go to your own provider.

## What the set cannot see

All 50 pull requests are isolated and each belongs to a single repository. Celmis links repositories through contracts: the HTTP routes each one serves and calls, and the packages it publishes and imports, for Python, TypeScript and JavaScript, Go and Java. The review uses those links to name consumers in other repositories. It is not a graph of every function call, and questions and the MCP `refs` tool search other repositories as text.

The benchmark has no sibling repository for such a link to cross. The graph was empty on all 50 pull requests and cross-repository findings contributed nothing to the score. That tells you the set cannot exercise the check. It is not evidence that the check works, and it is not evidence that it fails. We do not claim a result for it from this table. To see it for yourself, index two of your own repositories where one calls the other and open a pull request that changes a route.

## What we would change in our own reading

- Do not read 17th of 50 as a verdict on the product. It describes one surface, single-repository review.
- Do not compare it with the public leaderboard. That is Martian's online benchmark, which samples fresh real-world pull requests and scores them differently. A rank from one benchmark says nothing about the other.
- Do not set our audited precision beside other tools. When we opened the 79 findings scored false under one judge, 33 were real defects missing from the gold set, 38 were wrong and 8 could not be settled. That is one auditor and one judge, with no second pass, and nobody audited the other tools. The full analysis is in [Auditing 79 false positives](/writing/auditing-79-false-positives/).
- Remember that the gold set is public. Martian lists training-data leakage as a known limit of static sets. We make no claim about it either way.

## How to reproduce it

The judges' verdicts on every Celmis comment, the run's cost and the merge script are in the repository under [`bench/martian-offline/`](https://github.com/Celmis-labs/Celmis/tree/main/bench/martian-offline). Rebuilding the table takes two commands:

```bash
git clone https://github.com/withmartian/code-review-benchmark
python3 bench/martian-offline/offline_table.py code-review-benchmark anthropic_claude-sonnet-4-5-20250929
```

The script reads Martian's published evaluations for that judge, adds the Celmis row and sorts every tool by F1. The other judges are `anthropic_claude-opus-4-5-20251101` and `openai_gpt-5.2`.

That reproduces the table, not the review. Re-running the review needs the 50 pull requests forked to an account where the tool can comment, a model key, and Martian's pipeline, whose steps run from `step0_fork_prs` to `step3_judge_comments`. Install and the first review are in the [guide](/docs/guide/).

## Sources

- Martian Code Review Bench repository, README, as read on 21 December 2026: <https://github.com/withmartian/code-review-benchmark>
- Celmis results and merge script: <https://github.com/Celmis-labs/Celmis/tree/main/bench/martian-offline>
