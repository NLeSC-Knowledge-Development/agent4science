# OpenSandbox

[OpenSandbox](https://open-sandbox.ai) is an open-source sandbox platform for
AI applications. It is a project of the
[Agentic AI Foundation (AAIF)](https://aaif.io/projects/opensandbox), with the
Apache 2.0 license.
See [Sandbox for agent](sandbox.md) for why and when to use a sandbox.

OpenSandbox is a sandbox *inside* the agent. Your agent or application asks a
server for a sandbox, then runs commands, code, and file operations in it
through an API. A sandbox can also hold a full coding agent, a browser, or a
desktop.

## How it works

| Part | What it does |
|---|---|
| Server | Creates, pauses, and deletes the sandboxes. |
| Runtime | Runs the sandboxes: Docker on one machine, or Kubernetes for many sandboxes. |
| SDKs, CLI, MCP | Let your code, your terminal (`osb`), or an agent with MCP use the sandboxes. Python, TypeScript, Java/Kotlin, C#, and Go have SDKs. |
| Network control | A policy for each sandbox sets the hosts that it can get to. |
| Credential Vault | Adds API keys to outbound requests. The code in the sandbox does not see the keys. |

!!! warning "A standard container shares the host kernel"

    By default, each sandbox is a standard container. For untrusted code, the
    administrator can set a stronger runtime on the server: gVisor, Kata
    Containers, or Firecracker microVMs. See
    [secure container runtime](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/secure-container.md).

## Requirements

- Docker, to run sandboxes on your machine.
- Python 3.10 or later and [`uv`](https://docs.astral.sh/uv/), for the server.

## Basic use

Start a local server:

```bash
uvx opensandbox-server@1.3.0 init-config ~/.sandbox.toml --example docker
uvx opensandbox-server@1.3.0
```

The example configuration has no API key, so the server asks you to type `YES`
at the start. Do this only on your own machine.

Then make a sandbox and run a command in it from Python:

```python
import asyncio
from opensandbox import Sandbox

async def main() -> None:
    sandbox = await Sandbox.create("alpine")
    try:
        execution = await sandbox.commands.run("echo 'Hello OpenSandbox!'")
        print(execution.logs.stdout[0].text)
    finally:
        await sandbox.destroy()

asyncio.run(main())
```

```bash
uv run --with opensandbox python quickstart.py
```

To let an agent such as Claude Code use sandboxes as a tool, use the
[OpenSandbox MCP server](https://github.com/opensandbox-group/OpenSandbox/blob/main/sdks/mcp/sandbox/python/README.md).

The MCP server does not need `OPEN_SANDBOX_API_KEY`. It sends the key to the
OpenSandbox server, so it needs a key only when that server has an API key
set. For the local server above, which has no API key, use:

```bash
opensandbox-mcp --domain localhost:8080 --protocol http
```

If the server has an API key (`server.api_key` or `OPENSANDBOX_SERVER_API_KEY`),
give the same key to the MCP server with `--api-key` or `OPEN_SANDBOX_API_KEY`.

## More information

- [OpenSandbox website](https://open-sandbox.ai)
- [OpenSandbox on GitHub](https://github.com/opensandbox-group/OpenSandbox)
- [Architecture](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/index.md)
- [Examples](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/examples/index.md), for example Claude Code and a code interpreter
