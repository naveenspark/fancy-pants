# zoom-out

`zoom-out` is the skill you use before an agent edits code it does not understand.

It makes the agent map the repo first:

- current branch and dirty state
- governing docs
- entry points
- callers and callees
- data flow
- ownership boundaries
- tests
- risks
- smallest safe next action

## Use It When

- You are in unfamiliar code.
- The change crosses layers.
- The last fix patched the wrong thing.
- You need to hand work to another agent.
- You want a map before a diff.

## Example Prompt

```text
Use $zoom-out to map the checkout validation path before changing it.
```

## Why It Exists

Agents are good at changing code. They are less good at knowing when they are changing the wrong code.

`zoom-out` slows the first move down so the rest of the work can go faster.
