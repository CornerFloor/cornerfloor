<p align="center">
  <img src="images/logo.png" width="112" alt="Cornerfloor logo: a small pixel-art office building with lit windows">
</p>

<h1 align="center">Cornerfloor</h1>

<p align="center"><b>An office for your AI coding agents.</b><br>
Every agent gets a desk. A boss hands out the work. You watch the floor.</p>

<p align="center">
  <a href="https://github.com/CornerFloor/cornerfloor/releases/latest"><b>Download the latest release →</b></a>
</p>

<p align="center">
  <img src="images/floor.png" width="900" alt="The Cornerfloor window: a pixel-art office with desks in departments, a list of desks on the left, and desks marked 'Needs you'">
</p>

Running one coding agent is easy. Running ten means ten terminal windows, and no quick way to tell
which one is working, which one has finished and which one is waiting for you.

Cornerfloor is a desktop app that puts them all in one window. Each desk is a real, live session of
the agent you already use. You can open any desk and type into it, or tell the boss what you need and
let it split the work.

## What it does

- **Shows who needs you.** Every desk says whether it is working, idle, stuck or waiting for an answer.
- **Runs a team.** The boss is an agent too. It gives desks work, waits for them and reads their replies.
- **Keeps track.** A shared task board shows what is to do, in progress, blocked and done.
- **Keeps desks out of each other's way.** A desk can work on its own git branch, and you can see its
  changes before you merge them.
- **Stays on your machine.** It runs on your own computer and uses the agent tools and accounts you
  already have. There is no Cornerfloor account, and dictation is transcribed locally.

It works with **Claude Code**, **Codex** and **Antigravity**. OpenCode support is experimental.

## One office, or a whole building

Give each project its own office, with its own boss and desks, and see them all from the headquarters.

<p align="center">
  <img src="images/floors.png" width="900" alt="The headquarters view: offices on one map, each drawn in its own style">
</p>

Offices come in 13 looks, from a plain floor to an arcade, a palace, a meadow and a dojo.

<p align="center">
  <img src="images/worlds.png" width="760" alt="The same small office drawn in four looks: arcade, sandstone palace, voxel meadow and rooftop dojo">
</p>

## Download

Grab the latest installer from the [**Releases page**](https://github.com/CornerFloor/cornerfloor/releases/latest).

| Platform | File | Notes |
|---|---|---|
| **Windows** (64-bit) | `Cornerfloor-Setup-<version>.exe` | One-click installer. |
| **macOS** (Intel) | `Cornerfloor-<version>-x64.dmg` | Open, drag to Applications. |
| **macOS** (Apple silicon) | `Cornerfloor-<version>-arm64.dmg` | Open, drag to Applications. |
| **Linux** (64-bit Intel/AMD) | `Cornerfloor-<version>-x86_64.AppImage` | `chmod +x` it, then start it. Needs FUSE, which most desktops have. |
| **Ubuntu, Debian** (64-bit Intel/AMD) | `Cornerfloor-<version>-amd64.deb` | `sudo apt install ./Cornerfloor-<version>-amd64.deb` |

After that, new versions come by themselves, with no account and no sign-in. On macOS the app downloads the update and you open it. [More about updates](docs/updates.md).

The installers are not code-signed yet, so Windows and macOS show a warning on the first start. See [Getting started](docs/getting-started.md). **Have 1.0.12 or older?** Download the new installer once by hand; your offices and settings stay.

## Before you install

Cornerfloor drives the agent CLI you already use. You need at least one of these installed and on your
`PATH`:

- [**Claude Code**](https://claude.com/claude-code) — the default, and the most complete experience.
- **Codex**, **Antigravity**, or **OpenCode** (experimental).

You sign in to those tools the way you already do. Cornerfloor adds no account of its own.

## Guides

- [**Getting started**](docs/getting-started.md) — install and open Cornerfloor.
- [**Your first office**](docs/first-run.md) — the setup screen, hiring your first desk, giving work.
- [**Dictation**](docs/dictation.md) — talk instead of type; everything stays on your computer.
- [**Updates & GitHub**](docs/updates.md) — keeping Cornerfloor current and connecting a repo.
- [**Troubleshooting**](docs/troubleshooting.md) — desks that won't start, missing `claude`, and more.
- [**FAQ**](docs/faq.md) — the short answers.

Changes in each version are in the [**changelog**](CHANGELOG.md).

## Status

Cornerfloor is in active development. Windows is the most tested platform. macOS and Linux builds have not yet been tried on a real Mac or a real Linux desktop. On macOS you finish each update by hand for now.

<sub>The pictures show demo offices with made-up desks. Cornerfloor is an independent project and is not
affiliated with Anthropic, OpenAI, Google or OpenCode. © 2026 Cornerfloor. All rights reserved.</sub>
