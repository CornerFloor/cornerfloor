# Getting started

Cornerfloor is a desktop app. Install it, make sure your agent CLI is on your `PATH`, and open it.

## 1. Install your agent CLI first

Cornerfloor runs the coding agent you already use — it doesn't replace it. Install at least one of:

- [**Claude Code**](https://claude.com/claude-code) (recommended) — `claude` on your `PATH`.
- **Codex**, **Antigravity**, or **OpenCode** (experimental).

Open a terminal and check it runs, for example:

```
claude --version
```

If that prints a version, you're ready.

## 2. Install Cornerfloor

Download the installer for your platform from the
[Releases page](https://github.com/CornerFloor/cornerfloor/releases/latest).

### Windows

Run `Cornerfloor-Setup-<version>.exe`. It installs for the current user and opens when it's done. A
Start-menu and desktop shortcut are created for you.

> Windows SmartScreen may show "Windows protected your PC" because the installer isn't yet
> code-signed. Choose **More info → Run anyway**.

### macOS

Open the `.dmg` that matches your Mac — `x64` for Intel, `arm64` for Apple silicon — and drag
**Cornerfloor** to **Applications**.

The macOS build isn't notarized yet, so the first launch needs one step:

1. Open **Cornerfloor** once; macOS refuses it.
2. Open **System Settings → Privacy & Security**, scroll down and choose **Open Anyway**.

You only have to do this once for each version you download.

### Linux

On Ubuntu or Debian: `sudo apt install ./Cornerfloor-<version>-amd64.deb`. Elsewhere: make the AppImage runnable with `chmod +x Cornerfloor-<version>-x86_64.AppImage` and start it. If it does not start, install FUSE (`fuse3`). Have a keyring, as GNOME and KDE desktops do; without one Cornerfloor cannot lock its signing key or keep you signed in to GitHub. Dictation is for Windows only.

## 3. First launch

The first time Cornerfloor opens, it walks you through a short setup — choosing your agent CLI and
where your projects live. See [Your first office](first-run.md) for what each step does.

## System requirements

- **Windows** 10 or 11, 64-bit, **macOS** 12 or newer (Intel or Apple silicon), or a
  64-bit Intel/AMD Linux desktop.
- An agent CLI (Claude Code, Codex, Antigravity or OpenCode) installed and signed in.
- Everything Cornerfloor stores stays in one folder on your computer.

Next: [Your first office →](first-run.md)
