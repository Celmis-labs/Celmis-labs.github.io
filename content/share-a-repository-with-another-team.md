Sometimes one team needs to read another team's code for a while: to build an integration, to plan a requirement, or to review something. The usual options are bad. Either they are added to the other team, and see everything for good, or they wait for answers from a developer who has other work. In Celmis the owner shares one repository with one other workspace, read-only, until a date, with the paths that must stay private hidden.

## Examples

- **An integration.** The payments team builds against the orders service and needs to read how orders are created and which fields exist. The orders team shares the repository with the payments workspace for 14 days and hides `config/**`.
- **Analysts in another department.** A business analysis group works in its own workspace and writes requirements for a product owned by another team. A share lets them check what the code does today before they write. See [requirements that fit the code](/requirements-that-fit-the-code/).
- **A review by another team.** An architecture or security group reads a repository for a fixed period and leaves no access behind when it ends.
- **A contractor or partner team.** They get exactly one repository, for exactly as long as the work lasts, and never the rest of the workspace.

## What the owner controls

| Choice | What it means |
|---|---|
| Who | One other workspace of the same installation. |
| What | One repository. A repository shared with you cannot be passed on. |
| Until when | From 1 day to 90 days (the installation can change the ceiling). A hard end. |
| Hidden paths | Up to 100 patterns the receiving side never sees, on top of the repository's own rules. |
| Questions | Whether the `ask` tool may answer from this repository. Off by default. |
| People | Who may be named on the share, and up to 50 people blocked without ending it. |

A share is read-only. The receiving members read it through their own MCP connection, from Claude, Cursor or another MCP client, with the code-reading tools. No review, no write and no webhook reaches the repository, and nothing is copied: the repository stays in the owner's workspace.

## What is written down

The owner's audit trail records each share being created, extended, narrowed or ended, with ids and counts and never code. The receiving side's trail shows only that a token has some shared repositories, not which or whose. The owner can end a share at any time, effective from the next call.

## What it gives the business

- **Work across teams starts sooner.** The integration or the requirement does not wait for someone to answer questions about code that already exists.
- **Access that ends by itself.** Nobody has to remember to remove a contractor or a temporary team.
- **A clear answer for audit.** Who could read what, and until when, is on record in the owner's workspace.

## What it does not do

- It is not a way to merge workspaces or to give write access.
- It does not run reviews on another team's code.
- It works between workspaces of one installation, not between two companies' separate installations.

## Plans

Making or extending a share needs a paid licence that grants sharing; see [pricing](/pricing/#build). Narrowing, blocking people and ending a share work in every build, so a lapsed licence never leaves a share you cannot close. The full reference is [Sharing a repository with another workspace](https://github.com/Celmis-labs/Celmis/blob/main/docs/SHARING.md).

## FAQ

### Can the other team see our secrets?

No. Secret files are never read into a question, and paths you hide stay hidden. The share adds nothing beyond read access to the code you chose.

### What happens when the share ends?

From the next call on, the repository disappears from the receiving side's tools. Their own repositories keep working.

### Do they need accounts in our workspace?

No. That is the point: they read the one repository from their own workspace and are never added to yours.
