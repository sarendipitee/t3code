# Subagents and delegation

For parallel edits, ask the agent to delegate each task in a separate Git worktree. **Uncommitted edits stay behind.** Without isolation, agents can edit the same files.

- **Same project**. The worktree starts at the parent thread's commit. Commit any required edits first.
- **Another project on the same machine**. The task runs in that project's folder, or in a worktree from its default branch. Moving the parent to another project leaves the task where it is. Deleting the parent or removing its project also deletes the task.
- **[Linked machine](./remote-access.md#link-another-environment)**. The worktree uses the target project's remote default branch when available. If it needs changes from your feature branch, give the agent a patch or a commit it can fetch.

Use `@` to suggest another model. A delegated agent can't exceed the parent's [permissions](./permission-modes.md).

Expand the work duration or tap the mobile agent count. Open a delegated thread to send instructions or approve work. Provider-native agents are read-only here. Message their parent instead.

Stopping the parent also stops delegated work. Finish or cancel it before archiving. Ask the parent to [watch PRs](./source-control.md#linked-pull-requests-and-watching).

## Delegation roles

When the agent delegates with `delegate_task`, it can pick a role that describes what the child should do. T3 Code ships with five built-in roles:

| Role            | Use for                                                             |
| --------------- | ------------------------------------------------------------------- |
| **Explorer**    | Read-only codebase search, tracing, and discovery                   |
| **Implementer** | Writing code, editing files, and implementing changes               |
| **Verifier**    | Running tests, builds, linters, and checking runtime behavior       |
| **Reviewer**    | Code review, diff audits, and finding bugs or regressions           |
| **Advisor**     | Architecture, design trade-offs, and planning without editing files |

The agent sees each role's "when to use" description and picks one for the task. You can ask for one directly (for example, "have the verifier run the tests"). A role only shapes the child's task and model—a delegated child still sees just its task, not the parent's history, and its permissions are still capped by the parent's.

Configure delegation in **Settings → Threads → Delegation**, or override it for one project in that project's settings (web and desktop):

- **Default model**: the provider and model for delegated tasks when no role sets its own. By default it inherits from the parent thread. `@model` in your prompt or an explicit target from the agent takes precedence over both the default and the role's model.
- **Roles**: give each built-in role its own provider and model (or inherit the default), edit its "when to use" description, or add optional instructions that T3 Code prepends to the child's task. Built-in roles can be disabled and reset to their defaults, but not removed.
- **Custom roles**: add your own with a name such as `security` or `qa`, plus its own description, prompt, and model. Tell the agent to use one by name in your prompt. Disabled roles aren't offered to the agent, and a delegation that names one is rejected instead of falling back.
