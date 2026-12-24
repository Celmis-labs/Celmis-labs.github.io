A team's output usually grows with the number of people who write code. The Software Factory breaks that link for part of the work: agents implement tasks people have specified, and the developers spend their time on what to build and on checking the result. The team stays the same size and finishes more of its backlog.

## The idea in one paragraph

Writing the code is only one part of a developer's day. Deciding what to build, reviewing it and owning it in production are the others. A coding agent can take over a growing share of the writing, but only if someone gives it a clear task, checks what it did and decides what gets merged. The factory is that workflow on your own server. People set the task, answer the questions it raises and decide at the gates their autonomy level keeps. Agents do the research, the written decisions, the steps and the pull requests. Developer time moves from typing to specifying and reviewing, and one developer can keep several tasks moving at once.

## Examples of work that fits

- **The backlog nobody gets to.** Well-described issues that are not urgent enough for a sprint: an export format, a missing filter, a settings page.
- **Work across several repositories.** A change to a shared contract and the consumers that must follow it. The factory plans it as steps with an order between them and opens one pull request per step.
- **Internal tools.** The first real job was one: a VS Code extension for the Celmis desktop companion.
- **Tests and documentation for existing code.** Writing them is slow for a person and easy to review, which is a good shape for an agent.

What fits badly: a task nobody can describe yet, a change with no tests or CI to check it, and anything where the hard part is a decision only people can take.

## What one real task looked like

The factory's first real job was on our own code: a VS Code extension for the Celmis desktop companion, run as one complex task. It produced research, 10 written decisions and 7 steps, with a pull request for each step. At autonomy level L2 the factory merged every pull request itself, once CI was green and the Celmis review was clean. The whole task cost $15.81 in API spend.

People set the task, answered the questions it raised, approved changes to CI files and raised the budget cap once. That is the shape of the work that stays with people: the inputs, the answers and the limits.

## Where people stay in charge

How far the factory goes alone is a setting with three levels:

- **L0:** a person approves the plan and the diff and merges.
- **L1:** a person decides the design of complex tasks; diffs that pass need nobody.
- **L2:** it merges on its own once the checks are green and the review is clean.

Budgets apply at every level: each run has one (default $5), and a task stops at a multiple of it. Secrets and an exhausted budget always stop the run, whatever the level. Model usage goes to your own provider key.

## What it means for the team

- **More finished tasks per developer.** The limit becomes how many tasks the team can specify and review, not how many it can type.
- **Senior time on decisions.** The written decisions (ADRs) are where a senior developer adds the most, and they are short to read.
- **Spend you can see.** Every run and every task has a budget, so the cost of a task is known before it is merged.

We do not quote a multiplier. How much more a team finishes depends on how well its tasks are described and how good its tests are. A two-week trial on real issues is the honest way to find out.

## What it does not do yet

- Runs on a developer's own machine are still being isolated.
- Deploy, a check after deploy and an automatic revert have not run end to end on our own repositories.
- It does not decide what to build. A vague task gets clarifying questions, not guesses.

## Try it

The factory is a separate module, off until an operator turns it on. There is a free trial: 14 days, up to 2 tasks and 1 repository. How it works step by step is on [Software Factory: from an issue to a merged pull request](/software-factory-issue-to-merged-pr/); the trial and the module are on [pricing](/pricing/#build).

## FAQ

### Does this replace developers?

No. It changes what their time is spent on. Someone still has to describe the task, answer its questions, review the decisions and own the result.

### What does a task cost?

It depends on the task and the model. The first real one, 7 steps and 10 written decisions, cost $15.81 in API spend. Budgets per run and per task keep it bounded.

### Can it merge to main without anyone looking?

Only at level L2, and only after green CI and a clean Celmis review. At L0 and L1 a person keeps the gates.
