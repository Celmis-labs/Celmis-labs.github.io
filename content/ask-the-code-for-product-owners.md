A product owner or business analyst can find out how the system behaves today without reading code or booking a developer: ask the question in plain language and read an answer that names the file and line it rests on. Celmis indexes a team's repositories on its own server, answers questions in the web chat, and checks every citation against the files before it shows a verdict. A `viewer` account reads and never writes, and its answers quote only code that person is allowed to see.

What the rest of the team gets from the same index: [Celmis for product teams](/for-product-teams/).

Why it pays off, with examples of requirements that would otherwise bounce: [requirements that fit the code](/requirements-that-fit-the-code/).

## The questions this is for

Most questions a product owner asks about a running system have an answer in the code, and nowhere else that is current:

- What happens to an order when the payment provider times out?
- Is the discount applied before or after tax?
- Which fields does the customer export actually include?
- Which services read the `subscription_status` value we want to rename?
- Was the migration that nobody has mentioned for three weeks merged?

Today the route to each answer is a developer, interrupted. The answer arrives as a paragraph in chat and goes stale within a sprint. With coding agents writing more of the code, this gets worse rather than better. Building is faster, so deciding and clarifying become the slow part, and the business cannot clarify well without knowing what the system does now.

## Step 1: give the right people access

A workspace admin invites people under **Invitations** and picks a role. Roles, lowest to highest, are `viewer`, `member`, `editor`, `admin` and `owner`. A `viewer` can read and ask, and never writes. That is the role for a product owner, an analyst, a project manager or a contractor.

Access follows the repositories. An answer quotes only code from repositories the asker may see, so giving the chat to someone outside the engineering team does not widen what they can read. Secret files such as `.env` and keys are never read into a question sent to the model.

## Step 2: ask the system, not one repository

A feature rarely lives in one repository. Group the repositories of one system into a project and ask the project. The answer streams as it is written and can quote code from every repository in the project.

Ask in your own language. The answer is written in the language of the question, whatever language the code and its comments are in. Identifiers, file paths and log lines are kept exactly as they appear in the source.

## Step 3: check the one line that matters

A product owner does not need to read the code. But a claim about money, permissions or data should not rest on a model's word. Every claim in an answer carries a file and a line, and after the answer is written Celmis re-checks each citation against the files on disk. A citation that fails is marked with the reason: the file does not exist, the line is outside the file, or the quoted code does not occur in the file. The statuses are listed on the [legacy codebase page](/onboarding-legacy-codebase/#the-citation-check).

So the working pattern is simple. Read the answer. If a decision depends on it, send the one cited line to a developer and ask "is this right?". That takes a minute, where the original question took a meeting.

## Step 4: documents for a business reader

A chat answer is good for one question. For a whole area, Celmis generates documents from the code: module documents, integration guides, and feature documents written for a product manager or analyst, with fewer technical details and more about how the system behaves. Each document records the commit and the model that produced it, and how many lookups the writer made against the index. A document with zero lookups was not researched, and says so.

Generated documents sit beside the cards the team writes itself. Only a person can mark a card `verified`. A card whose code changed after its source commit reads `needs-review`, so stale text is visible rather than silent. Why that matters more than the prose is argued in [documentation that goes stale loudly](/writing/documentation-that-goes-stale-loudly/).

## When the question is about a change

When a product owner asks "what breaks if we rename this field?", the honest answer has two parts. A question in the chat finds code in other repositories by matching names. That is a heuristic, and the answer may miss a consumer that reaches the field by another name. The check that knows the contract between services runs on the pull request: [breaking-change detection](/breaking-change-detection-across-repositories/) names each consumer in another repository with file and line before the change merges. Ask the chat to scope the work, and let the review confirm it.

If the team links pull requests to Jira, the reviewer also reads the task and checks the change against its acceptance criteria. That is described in [Jira context for code review](/jira-context-for-code-review/).

## What it does not do

- It does not recover why a decision was made. The code shows what the system does. The meeting behind a business rule was never in the code.
- It does not replace the developer for a decision. It removes the interruption for finding out the current behaviour, and leaves the judgment where it was.
- It does not answer from a repository that is not indexed. If an answer cites nothing, check the Repositories page.
- It does not prove calls between repositories in questions. Across repositories, names are matched. Contract links are used in pull-request review.
- It does not include a model or a hosted edition. Celmis runs under `docker compose` on your own machine, with your own provider key or a local model.

## FAQ

### Can someone who does not code really use it?

Yes. They type a question in the web chat in the language they work in and get an answer in the same language. The citations are there for checking, not for reading every time.

### Can a viewer see code they should not?

No. Answers quote only repositories the person has access to, and a `viewer` cannot change anything in the workspace.

### What does it cost?

Celmis is free for up to five people, and you pay your own model provider. Plans above that are on the [pricing page](/pricing/).

Installation takes three commands and is in the [guide](/docs/guide/#quick-start). For the engineering side of the same index, see [understanding a legacy codebase](/onboarding-legacy-codebase/), [changing legacy code](/changing-legacy-code-callers-first/) and [cross-repository code search](/cross-repository-code-search/). More pages like this are under [guides](/guides/).
