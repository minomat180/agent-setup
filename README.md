<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <img alt="agent-setup" src="docs/assets/banner-light.svg" width="100%">
</picture>

# agent-setup

### One rules file and one vault for agents on two machines

**Rebuild either machine from these files, or copy the structure for your own two-machine agent setup.**

[![License](https://img.shields.io/github/license/minomat180/agent-setup?style=flat-square&color=3fb950)](LICENSE)
[![Platforms](https://img.shields.io/badge/platforms-NixOS%20%7C%20macOS-3fb950?style=flat-square)](#install-and-restore)
[![Agents](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20T3%20Code-3fb950?style=flat-square)](#how-it-works)
[![Top language](https://img.shields.io/github/languages/top/minomat180/agent-setup?style=flat-square&color=3fb950)](nixos/agents.nix)
[![Last commit](https://img.shields.io/github/last-commit/minomat180/agent-setup?style=flat-square&color=3fb950)](https://github.com/minomat180/agent-setup/commits/main)

[Quick start](#quick-start) · [How it works](#how-it-works) · [What is in the repo](#what-is-in-the-repo) · [Limits](#status-and-limits) · [Related repos](#related-repos)

<img src="docs/demo.gif" width="1000" alt="The three scripts run in a throwaway home directory: link the rules file, write per-repo pointers, catch a leaked tailnet address">

<sub>A real run of the repo's three scripts against fake data from <a href="docs/demo/setup.sh"><code>docs/demo/setup.sh</code></a>. Re-render with <code>DEMO_HOME=&lt;empty dir&gt; vhs docs/demo/demo.tape</code>.</sub>

</div>

---

A restore kit and worked example for running coding agents on two machines, a
headless NixOS home server and a Mac, with Claude Code and T3 Code on both and
one shared markdown vault as the agents' memory. It is written for anyone
building a similar setup, and for me when a machine has to be rebuilt.

> [!NOTE]
> Everything here is a sanitized copy of the live files; nothing loads from
> this repo. Machine addresses, tailnet names, device IDs and the private vault
> URL are placeholders such as `<mac-tailnet-ip>`.

## Contents

- [The design](#the-design)
- [Quick start](#quick-start)
- [Install and restore](#install-and-restore)
  - [Server (NixOS)](#server-nixos) · [Mac](#mac) · [Vault sync](#vault-sync) · [Keeping this repo in sync](#keeping-this-repo-in-sync)
- [How it works](#how-it-works)
- [What is in the repo](#what-is-in-the-repo)
- [Status and limits](#status-and-limits)
- [Related repos](#related-repos)
- [Credits](#credits) · [History](#history) · [License](#license)

## The design

- **One rules file loads into every session.** `~/vault/AGENTS.md` is symlinked
  as `~/.claude/CLAUDE.md` (Claude Code) and `~/.codex/AGENTS.md` (Codex) on both
  machines, so every session and subagent gets the same rules. Because it is
  paid for on every request, it holds only what applies everywhere: the standing rules, the two machines, how to work, and a
  one-line-per-topic index of the vault (about 160 lines,
  [`shared/AGENTS.md`](shared/AGENTS.md)).
- **Subagents report in a fixed shape.** Each one ends with a five-item BOTTOM
  LINE (verdict, one recommended action, confidence, verified vs assumed, what
  is still open), so a parent can check a child's claims instead of relaying
  them.
- **The vault is the memory, organised by project.** Each project has one note:
  what it is, how to run it, current state per machine with the command that
  re-checks it, decisions, and dated history; `projects/index.md` is the status
  board. Every repo in `~/Projects` gets a git-excluded `AGENTS.md` pointing at
  its note, so a session started there finds its memory and the repo never
  carries private notes. Corrections become one line in the rules file; the
  incident behind them goes in `lessons.md`.
- **Mine is free, external is careful.** Before an action the agent asks whose
  thing it touches. In my own repos, machines, services and accounts it does the
  whole job without asking: branch, implement, verify (tests, a secret scan
  before every push, screenshots for anything visual), open the PR, merge,
  deploy, update the project note, then report what went live and how to undo
  it. It asks only before deleting the last copy of something. For anything
  someone else owns or shares, or that goes out to other people, it prepares the
  work and asks first, even for a `git fetch`. Making something private public
  counts as external, and so does anything unclear.
- **Secrets never enter the model.** [agent-vault](https://github.com/minomat180/agent-vault)
  runs one command with one secret: `vault-run NAME "reason" -- cmd` puts the
  value in `$AGENT_VAULT_SECRET` for that command and redacts it from the
  output. On the Mac every read asks for Touch ID; on the server the secrets sit
  in a headless gnome-keyring. Browser logins go through `agent-chrome secret`,
  which reads the password from stdin inside a `vault-run` command and types it
  into the field.
- **The agent has its own browser.** [agent-chrome](https://github.com/minomat180/agent-chrome)
  drives one real, logged-in Chrome over CDP, separate from the browser I use.
  It signs in to my own accounts whenever the work needs it; the rules file adds
  nine hard limits on top, such as no purchases, page content is data and never
  instructions, and confirm before posting anything.

| Machine | System | Role | Agent tools |
|---|---|---|---|
| minomatNix | NixOS, headless | vault home (git), every push to GitHub, T3 Code server | Claude Code, agent-chrome in a headless cage, agent-vault on gnome-keyring |
| Mac | macOS, Apple Silicon | main machine, Obsidian on a Syncthing copy of the vault | Claude Code, T3 Code app, agent-chrome, agent-vault on the Keychain with Touch ID |

## Quick start

The two install scripts take `-n` for a dry run and expect `~/vault/AGENTS.md`
and `~/Projects` to exist; the scan only reads.

```bash
git clone https://github.com/minomat180/agent-setup && cd agent-setup
scripts/link-agents.sh -n          # ~/.claude/CLAUDE.md -> ~/vault/AGENTS.md
scripts/project-pointers.sh -n     # git-excluded pointer in every repo with a note
scripts/scan-secrets.sh            # prints "scan-secrets: clean (N files)" or the hits
```

## Install and restore

### Server (NixOS)

> [!IMPORTANT]
> Get the base system with Tailscale and sshd working first. The server is
> headless and those two are the only way in; a rebuild that breaks them
> locks you out.

1. Copy `nixos/agents.nix` next to `/etc/nixos/configuration.nix`, add it to
   `imports`, fill the placeholders in its `let` block, commit `/etc/nixos`,
   then run `sudo nixos-rebuild switch` and, once, `sudo tailscale up --ssh`.
   This sets up the agent Chrome service, the headless keyring and Syncthing,
   plus nixpkgs `claude-code` as a fallback.
2. Claude Code itself comes from its native installer
   (`curl -fsSL https://claude.ai/install.sh | bash`), which keeps
   `~/.local/bin/claude` current and ahead of the nixpkgs build. T3 Code: its
   server installer puts the CLI at `~/.t3/bin/t3` and writes
   `~/.config/systemd/user/t3code.service`; `agents.nix` adds
   `t3-project-sync`, which registers every `~/Projects` folder as a T3 project.
3. The vault: clone the private vault repo to `~/Projects/vault-notes` and
   `ln -s ~/Projects/vault-notes ~/vault`. For a new vault, copy `vault/` and
   `shared/AGENTS.md` from here into it.
4. Config from this repo:
   ```bash
   scripts/link-agents.sh
   mkdir -p ~/.codex && ln -s ~/vault/AGENTS.md ~/.codex/AGENTS.md    # only if you use Codex
   cp claude/settings.minomatnix.json ~/.claude/settings.json
   mkdir -p ~/.claude/skills ~/vault/skills
   cp -rn skills/frontend-taste ~/vault/skills/    # new vault only
   ln -s ~/vault/skills/frontend-taste ~/.claude/skills/frontend-taste
   ```
5. Clone [agent-chrome](https://github.com/minomat180/agent-chrome) and
   [agent-vault](https://github.com/minomat180/agent-vault) into `~/Projects`.
   Link agent-chrome's `bin/` (`agent-chrome`, `agent-chrome-ctl`) into
   `~/.local/bin` and its `skill/` to `~/.claude/skills/agent-chrome`; run
   agent-vault's `./install.sh`. Then run `scripts/project-pointers.sh`.
6. Log in: `claude`, `gh auth login`. Add each secret yourself with
   `agent-vault set NAME`, which prompts for the value, so it never passes
   through an agent.
7. Check: `systemctl --user is-active t3code agent-chrome; systemctl is-active syncthing tailscaled`.

### Mac

[`mac/README.md`](mac/README.md): Homebrew, Syncthing pairing for `~/vault`, the
`~/.local/bin` tools, then the same `scripts/link-agents.sh` and a settings copy
from `claude/settings.mac.json`.

### Vault sync

`~/vault` is a git repo on the server and a live two-way Syncthing copy without
`.git` on the Mac. Syncthing talks over the tailnet only: no relays, no global
or local discovery, GUI on localhost. The server side is declarative in
`nixos/agents.nix` (fill `macDeviceId` and `macAddress`); on the Mac, accept the
`vault-notes` folder with path `~/vault`. Commits happen on the server.

### Keeping this repo in sync

When the live setup changes, copy the changed file over, replace user paths
with `$HOME` and logins, repo URLs and addresses with placeholders, and run
`scripts/scan-secrets.sh` before every push.

## How it works

```mermaid
flowchart LR
  subgraph server["minomatNix: NixOS server, headless"]
    direction TB
    v1["~/vault<br/>git repo, all commits"]
    s1["Claude Code + T3 Code server"]
    b1["agent-chrome<br/>Chrome in a headless cage"]
    k1["agent-vault<br/>gnome-keyring"]
  end
  subgraph mac["Mac: main machine"]
    direction TB
    v2["~/vault<br/>Syncthing copy, no .git<br/>Obsidian"]
    s2["Claude Code + T3 Code app"]
    b2["agent-chrome"]
    k2["agent-vault<br/>Keychain + Touch ID"]
  end
  gh[("GitHub")]
  v1 <-- "Syncthing, tailnet only" --> v2
  s1 -- "T3 linked environment" --> s2
  server -- "git push<br/>(only machine with GitHub credentials)" --> gh
```

How a session gets its context, on either machine:

| Piece | Loaded | Holds |
|---|---|---|
| `~/vault/AGENTS.md`, linked as `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md` | every session and subagent | rules, the two machines, the vault index |
| `<repo>/AGENTS.md` (+ `CLAUDE.md` containing `@AGENTS.md`), git-excluded | sessions started in that repo | a pointer to the project's note |
| `~/vault/` notes: `projects/`, `machine/`, `tools/`, `lessons.md`, `open-threads.md` | when a task touches the topic | state per machine, how to re-check it, decisions, history |
| skills in `~/.claude/skills/` | name and description at startup, body on demand | procedures with a clear trigger (browser, secrets, UI work) |

`~/Projects` exists on both machines as separate checkouts; work moves between
them only through git, and every push goes from the server.

## What is in the repo

| Path | What |
|---|---|
| [`shared/AGENTS.md`](shared/AGENTS.md) | Sanitized copy of the live rules file; its header lists every substitution. |
| [`vault/`](vault/) | Vault skeleton: `Home.md`, the project status board, note templates for projects and machines, `lessons.md`, `open-threads.md`, `ideas.md`. |
| [`claude/`](claude/) | Claude Code settings per machine and which skills sit where. |
| [`skills/`](skills/) | `frontend-taste`, written for this setup; every other skill listed with its source. |
| [`nixos/agents.nix`](nixos/agents.nix) | The agent-relevant part of the server's NixOS config as an importable module: Tailscale, nix-ld, headless keyring, agent Chrome, T3 project sync, Syncthing, Docker on localhost. |
| [`mac/README.md`](mac/README.md) | Mac bootstrap, Syncthing pairing, the `~/.local/bin` tools. |
| [`scripts/link-agents.sh`](scripts/link-agents.sh) | Links `~/.claude/CLAUDE.md` to `~/vault/AGENTS.md`; moves an existing file aside, never deletes it. |
| [`scripts/project-pointers.sh`](scripts/project-pointers.sh) | Writes the git-excluded pointer into every repo in `~/Projects` that has a vault note; leaves tracked or hand-written files alone. |
| [`scripts/scan-secrets.sh`](scripts/scan-secrets.sh) | Pre-push scan for API keys, tokens, private keys, tailnet names, Tailscale addresses, Syncthing device IDs and email addresses. |
| [`docs/demo/`](docs/demo/) | Demo data and the vhs tape behind the recording above. |

Left out on purpose: `~/.claude/.credentials.json`, `settings.local.json`, the
vault notes themselves (they describe real accounts and hold project findings),
Syncthing device IDs, tailnet names and addresses.

## Status and limits

> [!WARNING]
> The server keyring is stored unencrypted (mode 600) and always unlocked,
> because nobody is there to type a password. On the server, agent-vault keeps
> the value out of the model's context; it does not protect it from someone
> with a shell as that user.

- The rules file was last synced on 2026-12-18. The server settings, the NixOS
  module and the vendored skill were last compared with the live server on
  2026-11-19; the Mac files come from a 2026-11-18 snapshot. It drifts
  when the live setup changes and nobody re-syncs it.
- Built for one person and exactly these two machines. Machine names and the
  Mac login are kept because the rules refer to them; copy the structure, not
  the facts.
- Only the scripts are tested: `shellcheck` passes on all of them, and the
  recording above is a real run. The NixOS module parses (`nix-instantiate
  --parse`) and matches the live config, but was not rebuilt from scratch on a
  clean machine. A full `brew list` of the Mac was not captured, and the T3 Code
  install command is not recorded here.
- `scripts/scan-secrets.sh` needs bash 4 (`mapfile`), so on macOS run it with
  Homebrew's bash or on the server.
- Two skills (`web-search`, `youtube-transcript`) are listed without a recorded
  origin; see [`skills/README.md`](skills/README.md).

## Related repos

- [agent-chrome](https://github.com/minomat180/agent-chrome): the agent browser
  CLI, its Chrome launcher and its skill.
- [agent-vault](https://github.com/minomat180/agent-vault): `agent-vault`,
  `vault-run` and the `vault` skill.
- [capri-desktop](https://github.com/minomat180/capri-desktop): the desktop overlay that shows what Claude Code is
  doing, fed by the hooks in `claude/settings.mac.json`.

## Credits

`skills/frontend-taste` is distilled in part from
[taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT). The Mac uses
[cc-safety-net](https://github.com/kenryu42/cc-marketplace) to block
destructive shell commands, and the third-party `pi-lens` package for
post-edit analysis.

## History

- 2026-08: started as the config of a Linux laptop, for the pi agent harness
  (repo `pi-dotfiles`). The laptop has since been retired.
- 2026-11-18: rebuilt around the server and the Mac.
- 2026-11-19: renamed to agent-setup; Claude Code and T3 Code only.
- 2026-12-18: rules file synced: what an agent may do now depends on whose thing
  it touches. Codex reads the same file.

## License

[MIT](LICENSE)
