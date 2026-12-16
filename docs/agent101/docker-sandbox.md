# Docker Sandboxes

[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) run an AI coding agent
in an isolated environment on your machine. This is a sandbox *around* the
agent: the full agent runs inside it, not only the code that the agent makes.
See [Sandbox for agent](sandbox.md) for why and when to use a sandbox.

## How it isolates the agent

Each sandbox is a microVM with its own kernel. It has its own file system,
network, and Docker daemon. The agent cannot get to the Docker daemon of your
host.

| What | What the sandbox gets |
|---|---|
| Your project | The directory that you give, mounted read-write. Use `--clone` to give a read-only mount and let the agent work in a private clone. |
| Network | Outbound traffic goes through a proxy on the host. A policy blocks all hosts that it does not allow. |
| API keys | The proxy adds your keys to the requests. The keys do not go into the VM. |

!!! warning "The mount is not a full barrier"

    With the default mount, the agent can write to your project files. Git
    hooks in `.git/` and build files can run on your host later. Examine them
    before you run them.

## Requirements

- macOS 14 or later on Apple silicon, Windows 11, or Ubuntu 24.04 or later.
- On Linux, KVM. Your user must be in the `kvm` group.
- A Docker account. `sbx login` opens a browser to sign in.
- Disk space. Each sandbox has its own VM and images.

Docker Desktop is not necessary. See the
[install page](https://docs.docker.com/ai/sandboxes/install/) for the install
command on each platform.

## Basic use

The CLI is `sbx`. These are the main commands:

```bash
sbx run claude .                # create a sandbox for Claude Code and start it
sbx ls                          # list the sandboxes
sbx exec -it <name> bash        # open a shell in a sandbox
sbx stop <name>                 # stop a sandbox, keep its contents
sbx rm <name>                   # delete a sandbox and its VM
```

The agents that it supports include Claude Code (`claude`), Codex (`codex`),
Copilot (`copilot`), Cursor (`cursor`), and OpenCode (`opencode`). The agent
`shell` gives a sandbox with no agent.

Store an API key once on the host. The command asks for the value:

```bash
sbx secret set anthropic
```

With a Claude subscription, you can use `/login` in Claude Code instead.

To let the agent get to more hosts, change the network policy:

```bash
sbx policy ls
sbx policy allow network <host>
```

## Templates

A template is the image that a sandbox starts from. Use `-t` to select one.
Docker supplies base images as `docker/sandbox-templates:<variant>`, for
example `claude-code` or `codex`.

We keep our own templates in
[GenAI4RSE/sandbox](https://github.com/GenAI4RSE/sandbox). They add these items
to the Docker base images:

- `zsh` with oh-my-zsh as the default shell
- The VS Code CLI, to edit files in the sandbox through a tunnel
- `bat`, `autojump`, `vim`, and `git-delta`
- `python` as an alias for `python3`

The images are on Docker Hub as `nlesc/sandbox:<variant>`. The variants are
`claude-code`, `codex`, `gemini`, `copilot`, `cursor-agent`, and `shell`.

```bash
cd /path/to/your/repo
sbx create -t docker.io/nlesc/sandbox:claude-code shell .
sbx exec -it <name> zsh
```

`sbx` does not add `docker.io` to an image name, so write the full name. Use
`sbx exec`, not `sbx run`, to get `zsh`. `sbx run ... shell` always starts
`bash`. The [repository README](https://github.com/GenAI4RSE/sandbox) shows how
to build the images and how to use the VS Code tunnel.

## More information

- [Docker Sandboxes documentation](https://docs.docker.com/ai/sandboxes/)
- [Security model](https://docs.docker.com/ai/sandboxes/security/)
- [`sbx` CLI reference](https://docs.docker.com/reference/cli/sbx/)
- [Custom templates](https://docs.docker.com/ai/sandboxes/customize/)
