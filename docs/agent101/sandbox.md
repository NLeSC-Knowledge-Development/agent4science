# Sandbox for agent

## Why use a sandbox

A coding agent runs commands on your machine with your user permissions. A bad
command, a malicious dependency, or a prompt injection in a file or web page
can then:

- Delete or change files outside your project.
- Read secrets, for example SSH keys, API keys, or browser data.
- Send data to an unknown host.

Most agents ask you to approve each command to prevent this. That is slow, and
after many prompts it is easy to approve a command without reading it. A
sandbox limits what the agent can get to. You can then let the agent work
without approvals, because a mistake stays inside the sandbox.

## When to use it

Use a sandbox when:

- You let the agent run without approvals (for example, the auto mode of
  your agent).
- You work with code or dependencies that you do not trust, for example a new
  repository or package.

A sandbox is not necessary when you approve each command yourself and the agent
only reads code.

A sandbox also has costs: more setup, and more disk space and memory.

For examples, see [Docker Sandboxes](docker-sandbox.md), a sandbox around the
full agent, [nono](nono.md), which can be a sandbox around the agent or
inside it, and [OpenSandbox](opensandbox.md), a sandbox inside the agent.

## Overview of agent sandbox:

distinguish two types of sandbox
sandbox is outside of an entire agent to provide secure env to use agent, e.g. a VM, microVM, docker sandbox, sandboxy
sandbox is inside of agent to execute code, run commands, use tools, and explore web. [Our focus]

overview of existing solution for the 2nd type of sandbox , e.g.

- https://aaif.io/projects/opensandbox
- https://github.com/containers/bubblewrap
- https://github.com/nolabs-ai/nono
- https://pydantic.dev/docs/monty