A requirement that the system cannot meet as written costs most when it is found late: after the estimate, in the middle of the sprint, or in review. When analysts and product owners can ask the code how the system behaves today, they find most of those conflicts before they write the requirement, and developers spend less time explaining why it cannot be built as written.

## Where the time goes today

A business analyst writes a requirement from what the business wants and from what people remember about the system. The memory is often out of date. Typical cases:

- The requirement says "refund to the original card", and the payment module only knows how to credit a wallet.
- A report should break revenue down by region, and orders do not store a region at all.
- A new discount should "stack with the loyalty discount", and the code applies only the larger of the two on purpose, because of a contract nobody mentioned.
- A field is to be renamed in the export, and three other services read that field by name.

None of these is hard to discover. Each one sits in a few lines of code. But the only way to read those lines today is to ask a developer. The question waits in a queue, the answer is a paragraph in chat, and the requirement is often written before the answer comes. The conflict then surfaces at estimation or in the pull request. By then the requirement has an owner, a deadline and a release plan around it.

## What changes when the analyst can ask the code

The analyst asks in plain language, in their own language, before writing:

- *Where is a refund sent when the original payment was by card?*
- *Which fields does an order store about the customer's address?*
- *Can two discounts apply to one order? Where is that decided?*
- *Which services read `export.customer_status`?*

The answer names the file and line it rests on. The analyst does not need to read the code, but can open the one line a claim about money or permissions rests on. Then the requirement starts from what the system does now:

- *"Today refunds go to the wallet (`payments/refund.py:88`). This change adds a card refund path."*

A developer reads one sentence and knows the size of the change. The same works for reports: a status report on a feature can say what is merged and where, not what someone believes was merged.

## What it gives the team

- **Fewer impossible requirements reach the sprint.** The conflict is found by the person writing the requirement, while it is still cheap to change.
- **Shorter clarification loops.** Developers answer "what does it do now?" less often, and answer "how big is this change?" instead.
- **Releases closer to plan.** Fewer requirements are rewritten after the estimate, so fewer release dates move because of them.
- **Reports that cite the code.** Release notes and status reports can point at the code they describe.

We do not have a measured figure for how much time this saves on your team, and it would depend on how often requirements bounce today. The quickest way to find out is to count, for one sprint, the requirements that changed after estimation because of something already in the code.

## How Celmis does it

- **A `viewer` role.** It reads and asks, and never writes. That is the role for an analyst, a product owner, a project manager or a contractor.
- **Answers that cite the code.** Every claim carries a file and a line, and Celmis checks each citation against the files after the answer is written.
- **Access follows the repositories.** An answer quotes only code from repositories the person may see. Secret files are never sent to the model.
- **Questions across repositories.** A feature that spans several services is asked as one project.

All of this is in every plan, including the free one. The step-by-step setup is on [Ask the code: answers for product owners and analysts](/ask-the-code-for-product-owners/).

What the rest of the team gets from the same index: [Celmis for product teams](/for-product-teams/).

When the analysts sit in another team's workspace, or the code belongs to a partner team, [sharing a repository for a fixed time](/share-a-repository-with-another-team/) lets them read it without being added to that team.

## What it does not do

- It does not replace the developer's estimate. It tells the analyst what exists, not how long a change takes.
- An answer can be wrong. That is why every claim carries a citation, and why a claim about money, permissions or data should be checked on the cited line.
- It reads code, not intentions. If a rule exists because of a contract, the code shows the rule, and a person still has to know the reason.

## FAQ

### Does the analyst need to know how to code?

No. The question and the answer are in plain language. The citation is there for the cases where a claim matters enough to check.

### Is this a paid feature?

No. Questions across repositories and the `viewer` role are in every plan, including Community. Sharing a repository with another workspace is part of a paid licence; see [pricing](/pricing/#build).

### Can the analyst see code they should not see?

No. An answer quotes only repositories the person may read, and paths the owner has hidden stay hidden.
