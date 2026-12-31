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

Via [Homebrew](https://github.com/p3bot/homebrew-tap) (Linux/macOS):

```bash
brew tap p3bot/tap
brew trust p3bot/tap

brew install p3bot/tap/start
brew install p3bot/tap/tk
brew install p3bot/tap/kagi
brew install p3bot/tap/snag
brew install p3bot/tap/webctl
```

`p3bot`, `kb`, and `hotseat` have no formula or tagged release yet. Install the latest commit with Go:

```bash
go install github.com/p3bot/p3bot/cmd/p3bot@latest
go install github.com/p3bot/kb/cmd/kb@latest
go install github.com/p3bot/hotseat/cmd/hotseat@latest
```

`library` is a CUE module, not a Homebrew formula — install from the CUE Central Registry (see [library](https://github.com/p3bot/library)).

Public projects are [MPL-2.0](https://opensource.org/licenses/MPL-2.0).
