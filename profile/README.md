# p3bot

CLI tools for AI agent workflows — context, tickets, shared knowledge, multi-agent teamwork, search, and browser automation.

| Project | Description |
| --- | --- |
| [p3bot](https://github.com/p3bot/p3bot) | Install and manage the p3bot toolkit (in development) |
| [start](https://github.com/p3bot/start) | Context-aware AI agent launcher powered by CUE |
| [library](https://github.com/p3bot/library) | Reusable CUE agents, roles, contexts, tasks, and skills |
| [tk](https://github.com/p3bot/tk) | Ticket board CLI for plain markdown documents |
| [kb](https://github.com/p3bot/kb) | Knowledge base for AI agents, built on git |
| [hotseat](https://github.com/p3bot/hotseat) | Run a team of AI agents in one chat on a single task |
| [kagi](https://github.com/p3bot/kagi) | CLI client for the Kagi search API |
| [snag](https://github.com/p3bot/snag) | Browser-backed web content fetcher |
| [webctl](https://github.com/p3bot/webctl) | Browser control for automated web interaction |

## Install

The tools run on Linux and macOS, and installing them needs [Go](https://go.dev/doc/install).

### With p3bot

Bootstrap the p3bot CLI, then use it to install the other tools:

```bash
go run github.com/p3bot/p3bot/cmd/p3bot@latest install p3bot
p3bot install kb
```

Tools are installed to `~/.local/bin`, which needs to be on your `PATH`.

p3bot support is being added tool by tool. If `p3bot install` reports `MANIFEST_MISSING`, use Go for that tool.

### With Go

```bash
go install github.com/p3bot/start/cmd/start@latest
go install github.com/p3bot/tk/cmd/tk@latest
go install github.com/p3bot/kb/cmd/kb@latest
go install github.com/p3bot/hotseat/cmd/hotseat@latest
go install github.com/p3bot/kagi@latest
go install github.com/p3bot/snag@latest
go install github.com/p3bot/webctl/cmd/webctl@latest
```

Or clone a tool's repository and run `go install ./cmd/<tool>` in it (`go install .` for kagi).

`library` is a CUE module, not a CLI. `start` fetches its modules from the CUE Central Registry (see [library](https://github.com/p3bot/library)).

Public projects are [MPL-2.0](https://opensource.org/licenses/MPL-2.0).
