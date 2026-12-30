<img src="assets/icon.svg" width="64" height="64" alt="">

# tazco-agentic-pdlc-factory

Ask the factory to **implement a story** from the tool you're already using. It should read the spec in Linear, follow the team's engineering practices, and leave a reviewable change in Git with progress linked back to the story.

**Status — design proposal.** The commands, integrations, and telemetry below are planned. The first flow to build is `implement`.

## One request, five entry points

| Where | How you'd start the same run |
| --- | --- |
| Agentic IDE | Ask the coding agent to run `factory implement TAZ-42`. |
| [T3 Code](https://t3.codes/docs/terminal) | Run the same command in the integrated terminal. |
| [GitHub Actions](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow) | Choose **Run workflow** and supply the flow and Linear issue ID via `workflow_dispatch`. |
| [Linear](https://linear.app/developers/agent-interaction) | Delegate a story to the factory or mention it on the issue. The goal is a one-click **Implement** button on any story-like issue. |
| Slack | Write `@factory implement TAZ-42` or [mention the app](https://docs.slack.dev/reference/events/app_mention/) in a thread describing the change. A local worker listens via [Socket Mode](https://docs.slack.dev/apis/events-api/using-socket-mode/). |

Each entry point checks the requester's permissions and resolves the target repository and story. If a Slack thread has no issue, the factory proposes a Linear story with acceptance criteria and asks for confirmation before coding. Repeated delivery of the same request should return the existing run.

## What makes a flow

A **flow** is a versioned recipe for a common software task, such as clarifying a requirement, implementing a story, fixing a bug, or reviewing a PR. It selects the skills, context, project memory, model for each step, guardrails, and evidence needed to finish.

We want two ideas from existing projects. [Matt Pocock's skills](https://github.com/mattpocock/skills) give us focused practices like `grill-me` for resolving ambiguity and `tdd` for testing behavior. [BMad Method](https://docs.bmad-method.org/) gives us a way to scale planning to the work. A clear change can go straight to a test. A larger idea may need design decisions and smaller stories first. [Load only the skills needed](https://agentskills.io/specification#progressive-disclosure) and keep one copy of the spec.

## Example — implement TAZ-42

Suppose the story says *“Export only the rows matching the active filter.”*

1. **Read the spec.** Linear owns the task, status, and acceptance criteria. Follow links to [Linear documents](https://linear.app/docs/documents) for shared requirements. If the expected behavior for an empty result is unclear, ask on the story and pause.
2. **Apply policy early.** Before editing, load the repository guidelines and relevant decisions. If exports must respect access controls, plan a test proving that a matching row the caller cannot see stays out of the file.
3. **Build and verify.** Write a failing behavior test, implement the smallest change that passes, then refactor. Run local checks. Repeat required checks in CI and have a reviewer verify the acceptance criteria and policy before merge.
4. **Leave a trail.** Use a branch like `TAZ-42/filtered-export` and commit meaningful increments, for example `✨ feat(export): respect active filters (TAZ-42)`. [Link the PR to Linear](https://linear.app/docs/github). Record the run ID, milestones, blockers, and verification results on the story. Reply where the request started with the outcome and links.

## How we'll measure it

Use [OpenTelemetry traces](https://opentelemetry.io/docs/concepts/signals/traces/) for each run and its steps. Group [metrics](https://opentelemetry.io/docs/concepts/signals/metrics/) by flow version and entry point. Keep story text, prompts, and secrets out of telemetry.

- **Usage** counts distinct runs started. Retries within a run count once.
- **Success rate** divides successful runs by all finished runs, including failures and cancellations. Show waiting and active runs separately.
- **Success depends on the flow.** For `implement`, require a linked PR with passing required checks and evidence for each acceptance criterion. Track eventual merge separately so we can tell how often the team accepts the result.
