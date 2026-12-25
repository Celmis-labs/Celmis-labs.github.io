Celmis is not only for the people who write the code. The decisions that cost a team most are made before the code: what to build, how big the change is, and what it touches. Celmis indexes all of a team's repositories once, on its own server, and every role reads that same index with the access it needs. A product owner asks how the system behaves today. A product engineer who owns several services sees what a change breaks in the others. An engineer reviews and fixes with the same context, and so do the coding agents.

## Product owners, product managers and analysts

The question a product owner asks most often is "what does the system do today?". The answer is in the code, and today the way to it is a developer, interrupted.

- **Ask the code, in your own language.** The answer is in the language of the question and names the file and line every claim rests on. Celmis checks each citation against the files after the answer is written. A sample answer: *"Refunds go to the wallet today (`payments/refund.py:88`)."*
- **A read-only account.** The `viewer` role reads and asks, and never writes. Answers quote only code from repositories that person may see.
- **Before the requirement, not after the estimate.** A requirement that conflicts with the code is cheapest to fix while it is being written. Examples are on [requirements that fit the code](/requirements-that-fit-the-code/).
- **Documents for a business reader.** Feature documents generated from the code are written for a product manager or analyst. Each one records the commit it was made from, so you can see how fresh it is.
- **Put a task to the Software Factory.** With a factory grant from the workspace owner, a product owner can create a task. An engineer with review rights on the repositories approves the plan and the diff, at the [autonomy level](/software-factory-issue-to-merged-pr/) the team set for that repository.

The setup, step by step: [let product owners and analysts ask the code](/ask-the-code-for-product-owners/).

## Product engineers and product builders

A product engineer often owns a feature end to end, across a frontend, two services and a shared package. The hard part of a change is rarely the change itself. It is knowing what else depends on it.

- **One index over every service you own.** A question about a feature is asked of a project, a group of repositories, and the answer can cite code from each one.
- **Review that looks past the changed repository.** A pull request that removes a route or a field gets a comment naming the consumer in another repository, with file and line. See [breaking-change detection](/breaking-change-detection-across-repositories/).
- **Routine work to the factory.** Tasks you can specify go to the [Software Factory](/software-factory-more-output-same-team/): written decisions first, then steps, each step its own pull request, inside a budget you set.
- **The same context for your coding agent.** Claude Code, Cursor or Codex read the same index over [MCP](/mcp-server-for-codebase/), so the agent sees the other repositories too.

## Engineers

For the engineers the product is what the rest of this site describes: [pull-request review](/self-hosted-ai-code-review/), a [dependency and CVE audit](/self-hosted-sbom-dependency-audit/) with a CycloneDX SBOM, and fixes opened as pull requests [from an alert](/alert-to-pull-request/). What changes when the rest of the team is on the same index is the number of interruptions. "What does this do?" goes to the chat. "Is this answer right?" comes to an engineer as one cited line.

## One installation, one set of rules

- **One access model.** Roles are per workspace: `viewer`, `member`, `editor`, `admin`, `owner`. What someone can read follows the repositories, for a person and for an agent alike.
- **Another team or a partner** can be given one repository, read-only and until a date, by [sharing it](/share-a-repository-with-another-team/).
- **Your server, your model.** Celmis runs under `docker compose` on one machine with the model provider you choose, or a local model. The code does not leave your network.

## What it costs

Questions across repositories, review, the dependency audit, MCP and the `viewer` role are in every plan, including the free one for up to five people. Paid plans start at $10 a seat a month, and modules such as the Software Factory are added per seat. Build the set you need on [pricing](/pricing/#build).

## What it does not do

- It does not replace a developer's estimate or judgment. It tells the product owner what exists, not how long a change takes.
- An answer can be wrong. That is why every claim carries a citation, and why a claim about money, permissions or data should be checked on the cited line.
- It reads code, not intentions. The meeting behind a business rule was never in the code.
- There is no hosted edition. Someone on the team runs it.

## FAQ

### Do product owners need to know how to code?

No. They ask in plain language and read the answer. The citations are there for the claims that matter enough to check.

### Can a product owner change code through Celmis?

A `viewer` cannot. With a factory grant a product owner can create a task, and the pull requests it produces are approved by people with review rights, at the autonomy level set for each repository.

### Is it one more tool for the engineers to run?

It replaces several. Search, review, dependency audit, generated documentation and agent context read one index with one set of access rules, on one machine.
