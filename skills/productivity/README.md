# Productivity

General workflow tools, not code-specific.

## User-invoked

Reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`).

- **[fresh-eyes](./fresh-eyes/SKILL.md)**: 5 independent agents, 1 aspect each, then a judge who checks every finding against the evidence and delivers the finished review, research or change.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[humanizer](./humanizer/SKILL.md)**: Rewrite AI-sounding text so it reads like the writer without changing what it says.
- **[deepen](./deepen/SKILL.md)**: Rewrite a prompt into a deeper version of the same task: what a top professional would add, the raw material, methods and tools, and outside proof it's right.
