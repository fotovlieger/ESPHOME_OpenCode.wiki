# ESPHome + opencode Development Setup

This wiki documents a containerised ESPHome development environment: one container
runs **opencode** (the AI coding agent), another runs the **ESP toolchain**
(ESPHome + esptool) that actually builds and flashes firmware.

The two containers share a single host directory, so the agent and the toolchain
always look at exactly the same files.

> [!NOTE]
> **`BoilerController` is just an example.** It is a specific ESP32-C3 ESPHome
> project used throughout this wiki to make the workflow concrete. The setup is
> generic — point it at any ESPHome project under `workspace/`.

---

## At a glance

```mermaid
flowchart LR
    User([You])

    subgraph host["Host: ~/AI"]
        Editor["Editor / IDE"]
        HGit["git / gh"]
        WS[(workspace/<br/>bind mount)]
    end

    subgraph net["docker network: espdev"]
        OC["opencode container<br/>(AI agent)"]
        TC["esp-toolchain container<br/>(esphome, esptool, sshd)"]
    end

    GH[GitHub]
    ESP[ESP32-C3]

    User --> Editor
    User -->|attach / exec| OC
    User --> HGit
    Editor --> WS
    HGit --> GH

    OC -- "ssh toolchain" --> TC
    OC -. "git / gh" .-> GH
    TC -- "compile / flash" --> ESP
    OC --- WS
    TC --- WS
```

- **Host** — you edit `workspace/` with your own editor and run `git`/`gh` as usual.
- **opencode container** — the agent's brain. Edits the same files and runs shell
  commands; holds the GitHub token it uses for its own `git`/`gh`.
- **esp-toolchain container** — the muscle. Runs `esphome` / `esptool` builds and
  uploads. Reached over SSH.
- **`./workspace`** — bind-mounted at `/workspace` in **both** containers, so paths
  are identical on either side.

## Editing from the host

Because `~/AI/workspace` is bind-mounted at `/workspace`, you keep working exactly
the way you always do — the container is not a wall between you and your code:

- Open the project in your own editor/IDE on the host (VS Code, Neovim, …).
- The agent edits the **same files**; changes appear instantly on both sides.
- Build artifacts the toolchain writes (`.esphome/`) show up on the host too.
- `git` works normally on the host as well — it is just a directory.

Nothing is copied in or out; the mount **is** the project.

## Why run opencode in a container?

An AI agent executes arbitrary shell commands. Run it directly on your host and a
bad command — a stray `rm -rf`, a script that overwrites dotfiles, a package
install that breaks the system — can damage your real environment. The container is
a **blast radius**:

- **Host OS and home directory are protected.** The agent cannot reach anything
  outside the mounted workspace and the two Docker volumes: no system packages, no
  `~/.config`, no other projects.
- **The filesystem is disposable.** It runs as an ordinary UID 1000 user; if it gets
  wedged, `docker compose down && up` gives you a clean one.
- **Credentials are isolated.** The GitHub token exists only in this container,
  never in the toolchain container.
- **Build tools stay off the host.** The heavy ESPHome/Espressif toolchain lives in
  the second container, keeping the host clean and reproducible.

> [!IMPORTANT]
> The **workspace is deliberately shared**, so it is *not* protected — that is the
> whole point, since the agent has to edit your code. Treat it like any working
> tree: commit early, push often, keep it under version control. Everything
> **outside** the mount is what the container protects.

## Quick start

```bash
cd ~/AI
docker compose up -d --build          # build + start both containers
docker exec -it opencode bash         # get a shell in the agent container
# ...or attach to the running TUI:
docker attach opencode
```

Then, from inside opencode, just ask it to build or flash — it will route the
commands for you.

## Pages

| Page | What it covers |
|------|----------------|
| [[Architecture]] | Containers, network, data flow, why two containers |
| [[Containers]] | Dockerfiles, images, users, mounts, volumes |
| [[Command Routing]] | How the `toolchain` shell wrapper decides local vs remote |
| [[Workflow]] | Day-to-day: edit, build, flash, logs, git |
| [[USB Serial Passthrough]] | Exposing `ttyUSB*` / `ttyACM*` without mounting `/dev` |
| [[Persistence and Restart]] | What survives restarts and what does not |
| [[Troubleshooting]] | Common failures and fixes |

## Repository layout

```
~/AI/
├── docker-compose.yml          # both services, network, volumes
├── .env                        # GITHUB_TOKEN + git author (not committed)
├── .gitconfig/.gitconfig       # token-based git credential helper
├── ssh/                        # id_ed25519 (agent → toolchain, GitHub)
├── opencode/
│   ├── Dockerfile              # agent image
│   ├── ssh_config              # "Host toolchain" → esp-toolchain
│   └── toolchain               # shell wrapper (command router)
├── toolchain/
│   ├── Dockerfile              # Ubuntu + esphome venv
│   └── entrypoint.sh           # sshd, key install, serial node watcher
└── workspace/                  # bind-mounted into both containers
    ├── opencode.json           # sets shell=/usr/local/bin/toolchain
    └── BoilerController/       # the ESPHome project (its own git repo)
```

> This documentation lives in the repository's **Wiki**, not in the `main` branch.

> [!NOTE]
> Secrets are never stored in the wiki. Values such as `GITHUB_TOKEN`,
> `secrets.yaml` (WiFi / OTA / MQTT) are referenced by name only.
