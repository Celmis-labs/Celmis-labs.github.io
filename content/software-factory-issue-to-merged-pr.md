The Celmis Software Factory, shipped in Celmis 3.4.0, takes a task, has a coding agent research and plan it, implements it in a sandbox and opens pull requests with the evidence and a Celmis review attached. How far it goes without a person is a setting. It runs on your own server, it needs a licence that grants it, and it is off by default.

What it changes for a team of a fixed size, with examples of work that fits: [more finished work from the same team](/software-factory-more-output-same-team/).

## From task to merged pull request

You type a task into the factory, or connect a tracker so that an issue in GitHub, GitLab, Jira or Linear starts one. An ordinary task gets a plan, an implementation, checks and a pull request. A task marked complex goes further:

1. **Research.** One read-only run gathers context from your own Celmis index (symbols, callers, cross-repository edges, dependency audit, documents), then compares options with their trade-offs. The agent may ask you clarifying questions first.
2. **Written decisions.** The run drafts ADRs, short records of each architecture decision. At the lower autonomy levels a person accepts, edits or rejects them.
3. **Steps.** A second run splits the work into steps, each with its repositories and a `depends_on` list. Steps with no order between them run side by side. The last step is always documentation.
4. **A pull request per step.** A step starts once every step it depends on has merged. Each one is planned, implemented, checked and opened as its own pull request.
5. **Checks and review.** Checks come from the step's plan, from the steps already merged and from your policy. Celmis reviews the pull request, and your repository's CI runs as usual.
6. **Merge.** Who merges depends on the autonomy level.

## Three autonomy levels

The workspace owner or the superadmin sets the level. The default is `L0`.

| Level | What it does | What a person does |
|---|---|---|
| `L0` | Stops at every gate | Approves the decisions, the steps, the plans and the diffs, and merges |
| `L1` | Lets a diff whose checks pass go on by itself | Approves an ordinary task's plan, decides a complex task's ADRs, and merges |
| `L2` | Designed to run on its own to a verified deploy, merging on green CI and a clean Celmis review | Steps in when something holds the task |

At `L1` and `L2`, a pull request with failed CI, or with critical or error review findings, goes back to the agent for rework, up to the policy's attempt limit. Then it waits for you.

At `L2` a merge needs green CI on the commit, a finished Celmis review with no critical and no error finding, a check that runs the code's tests (documentation-only changes excepted) and room in the budget. A pull request that does not qualify stays open, with the reason on the task.

Before you choose `L2`, know that it does not ask anyone about protected paths or files that run in CI. Such changes are listed in the task's evidence, not held. The secrets check and the money limit still stop work. So do changes outside the plan's files, and an agent that reports its work as unfinished or unverified.

## Budgets

There are two money limits. Each run has its own budget, 5 USD by default. Each task has a cap equal to the run budget multiplied by a setting, five times by default. For a complex task the cap covers the task and all its steps together.

A run that would pass the cap is not made, and the task waits for the owner to raise the limit. Retrying a step does not reset the spend.

## Where runs happen

**On the server.** A server runner claims each run, and the agent works in a short-lived container of its own. The model is reached through the LiteLLM gateway with your workspace's own provider key, under a per-run key that carries the run's budget. The engine is Claude Code by default, or OpenCode. The runner holds no database address and no git token.

**On a developer's machine.** A separate companion application, not yet publicly available, registers a runner for that person, and "Start on my machine" sends the task's next clarify, plan and implementation runs there, on the developer's own subscription. Those runs do not count against the task's cap. The checks Celmis runs itself stay on the server, so a task with checks still needs a server runner. Isolation of local runs is not finished.

## Switching it on

Nothing runs until an operator sets `CELMIS_FACTORY_ENABLED=true`. You also need a licence that grants the factory and a per-person grant for everyone except the workspace owner and the superadmin. Server runs need the gateway, the factory containers, two images built on your host and a server runner. The order is in the [operator runbook](https://github.com/Celmis-labs/Celmis/blob/main/docs/FACTORY.md).

## Try it free

A trial key covers 14 days, up to 2 tasks and 1 repository. Open *Factory* on your installation: without a licence it shows the installation id. Send that id to us, as described on the [pricing page](/pricing/#factory), and paste the key you get under *Admin, Health*. The key works only on that installation, and an installation gets one trial.

When the trial ends, running work is asked to stop and hand its work back, and the history stays readable.

## First real job

We gave the factory one complex task: build a VS Code extension for Celmis factory tasks, in the repository of the companion app.

- 7 steps and 10 ADRs.
- Each step had its own plan, implementation, checks and pull request.
- The autonomy level was `L2`. The factory merged every pull request after green CI and a clean Celmis review.
- API spend for the whole task was $15.81.

People were still involved. They set the task, answered the agent's questions, approved changes to CI files and raised the money cap once. The released `L2` no longer asks for that CI approval.

That repository has no continuous delivery, so this job did not exercise deployment, post-deploy checks or revert.

## What it does not do (yet)

- **Deployment has not been shown working.** By design Celmis does not deploy and holds no deploy credentials. It reads what your repository's own delivery pipeline reports for the merge commit. At `L2` a failed deploy is meant to open a draft revert pull request for a person to merge. The first job did not exercise any of this.
- **Local runs are not finished.** Isolation is still in progress, and running on a personal subscription has not been shown as an everyday flow.
- **One run cannot be stopped by itself.** You can switch off a workspace, revoke a runner or remove a person's access.
- **A budget is not exact to the cent.** The gateway counts spend after each call, so one large call can go past a run's budget.

## FAQ

### Is it on after I update to 3.4.0?

No. It stays off until you set `CELMIS_FACTORY_ENABLED=true`, and the licence and the grants still apply.

### Can I try it without paying?

Yes. A trial key covers 14 days, up to 2 tasks and 1 repository on one installation. See [Try it free](#try-it-free).

### Does it use my Claude subscription on the server?

No. Server runs use an API key or a local model. A subscription is used only on your own machine, in the vendor's own program signed in by you.

### Can it push to my main branch without asking?

Changes arrive as pull requests. At `L0` and `L1` a person merges. At `L2` the factory merges when the conditions above hold, so choose that level per workspace with care.

Installation of Celmis itself is in the [guide](/docs/guide/#quick-start). For the trial and the module, see the [pricing page](/pricing/#factory). More pages like this are under [guides](/guides/).
