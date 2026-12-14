# nono

[nono](https://nono.sh) is a sandbox for AI agents. It uses the security
features of the operating system kernel: Landlock on Linux and Seatbelt on
macOS. It does not use a container or a VM, and it does not need root.
See [Sandbox for agent](sandbox.md) for why and when to use a sandbox.

You can use nono in two ways:

- **Around the agent.** The `nono` command runs a full agent, for example
  Claude Code, in a sandbox.
- **Inside the agent.** A sandbox for each tool or command that the agent
  runs. If you build your own agent, the Python library gives you this.

The sandbox is fixed when it starts. All processes that start in it get the
same limits.

## The defaults

| What | Default |
|---|---|
| Files | Blocked. You give access to each directory. Paths such as `~/.ssh` and `~/.aws` stay blocked. The agent can write to `/tmp`. |
| Network | **Allowed.** Use `--block-net` to block it, or `--allow-domain` to allow only some hosts. |
| API keys | Optional proxy on the host. The agent gets a placeholder token, and the proxy adds the real key to each request. |

!!! warning "The network is open by default"

    nono does not block the network by default. Add `--block-net` or
    `--allow-domain` if the agent must not send data out.

## Around the agent

Put the agent command after `--`:

```bash
nono run --allow . -- claude                                    # read and write the current directory
nono run --allow . --allow-domain api.anthropic.com -- claude   # only this host
nono run --dry-run --allow . -- claude                          # show the permissions, do not run
```

A profile keeps the permissions for one agent. The
[nono registry](https://registry.nono.sh) has profiles for common agents:

```bash
nono pull nolabs-ai/claude
nono run --profile nolabs-ai/claude --allow . -- claude
```

nono can also keep a snapshot of your files and undo the changes of a run. See
[rollback](https://nono.sh/docs/cli/features/atomic-rollbacks).

## Inside the agent

nono can give each tool that the agent runs its own sandbox. For example, `jq`
can read the project but not write to it, and `curl` can have its own network
rules. A tool does not get the permissions of the agent, and the agent does not
get the permissions of a tool. You set this in a profile. See
[tool sandbox](https://nono.sh/docs/cli/features/tool-sandbox).

If you build your own agent in Python, use the
[`nono-py`](https://nono.sh/docs/python/overview) library. It runs a command
in a sandbox and returns the result:

```python
from nono_py import AccessMode, CapabilitySet, sandboxed_exec

caps = CapabilitySet()
caps.allow_path("/usr", AccessMode.READ)                 # to start Python
caps.allow_path("/workspace", AccessMode.READ_WRITE)
caps.block_network()

result = sandboxed_exec(caps, ["/usr/bin/python3", "script.py"], cwd="/workspace", timeout_secs=30.0)
print(result.exit_code, result.stdout)
```

Your agent stays outside the sandbox. It can run each command with different
permissions. The command gets no access by default, not even to system
directories, and no environment variables. Give the full path of the command.

## Requirements

- Linux with Landlock turned on, macOS, or Windows with WSL2 (fewer features).
- For `nono-py`: Python 3.10 or later, on Linux or macOS.

!!! note "Landlock"

    Landlock is a Linux kernel feature that lets a process limit its own access
    to files and network ports. Some Linux distributions include it but do not
    turn it on. To check that it is on, run `cat /sys/kernel/security/lsm`. The
    list must contain `landlock`.

See the [install page](https://nono.sh/docs/cli/getting_started/installation).

## More information

- [nono documentation](https://nono.sh/docs)
- [How nono works](https://nono.sh/docs/cli/internals/overview)
- [nono on GitHub](https://github.com/nolabs-ai/nono)
- [nono-py on GitHub](https://github.com/nolabs-ai/nono-py)
