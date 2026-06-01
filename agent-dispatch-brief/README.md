# agent-dispatch-brief

`agent-dispatch-brief` turns a vague task into a work order another coding agent can actually finish.

It is not a coding skill. It is a delegation skill.

## What It Produces

- objective
- context
- allowed file touch set
- out-of-scope items
- acceptance criteria
- validation commands
- risk notes
- dependencies
- human judgment needed

## Use It When

- You want to send work to another agent.
- A bug report is too messy to implement directly.
- A plan contains several tasks and needs one narrow slice.
- A PR review finding needs a safe implementation brief.

## Example Prompt

```text
Use $agent-dispatch-brief to turn this bug report into a brief for another coding agent.
```

## Why It Exists

Agents need constraints. Without them, they expand scope, touch too many files, and report success without proving the right thing changed.

This skill makes the work small enough to hand off and specific enough to review.
