# Fancy Pants

Codex skills for agents with manners, taste, and better pants.

Fancy Pants is a growing collection of skills for people who want their AI coding agents to act less like interns with espresso and more like connoisseurs in velvet pants.

Vibe coding is fast. It also makes agents touch code before they understand it, and it makes people dispatch agents with briefs like "fix this." Fancy Pants gives those agents better habits before the chaos starts.

The opening pair:

- `zoom-out`: map the repo before editing it.
- `agent-dispatch-brief`: write a scoped brief before sending work to another agent.

More pants may arrive.

## Install

Clone the repo and copy the skill folders you want into your Codex skills directory:

```bash
git clone https://github.com/naveenspark/fancy-pants.git
mkdir -p ~/.codex/skills
cp -R fancy-pants/zoom-out fancy-pants/agent-dispatch-brief ~/.codex/skills/
```

If your Codex home is somewhere else, copy the folders into `$CODEX_HOME/skills`.

## Use

Before editing unfamiliar code:

```text
Use $zoom-out to map this area before changing it.
```

Before handing work to another agent:

```text
Use $agent-dispatch-brief to turn this request into an implementation brief.
```

## The Workflow

1. Use `zoom-out` when the agent does not understand the code yet.
2. Use `agent-dispatch-brief` when the work needs to be delegated.
3. Give the next agent a small task, a file touch set, acceptance criteria, and validation commands.

This keeps AI coding from becoming a pile of confident diffs.

## Skills

### `zoom-out`

Maps docs, entry points, callers, data flow, tests, constraints, and the smallest safe next action. It is for understanding before editing.

### `agent-dispatch-brief`

Turns a messy plan, bug report, spec, or review finding into a narrow implementation brief. It is for delegation, not implementation.

## License

MIT
