# FAQ

**What is Cornerfloor?**
A desktop app that runs several AI coding-agent sessions side by side in one window. Each session is a
"desk"; a "boss" desk can hand out work and collect the results.

**Which agents does it work with?**
Claude Code (recommended), Codex and Antigravity. OpenCode is experimental. You install and sign in to
those tools yourself; Cornerfloor drives the one you choose.

**Do I need a Cornerfloor account?**
No. There's no sign-up and no Cornerfloor server. It runs on your computer and uses the agent accounts
you already have.

**Does it send my code anywhere?**
Cornerfloor itself doesn't. Your agent CLI talks to its own provider exactly as it does in a terminal —
that doesn't change. Dictation is transcribed locally and isn't uploaded.

**Is it free?**
It's free to download while in active development. Paid plans may come later; this page will always say
what's current.

**What does it cost to run?**
Whatever your agent CLI costs you. Each desk is a real session of that tool and uses your usual plan or
API usage.

**Which platforms?**
Windows (64-bit) is the most tested. There are builds for macOS (Intel and Apple silicon) and for 64-bit Intel/AMD Linux (AppImage and `.deb`), not yet tried on a real Mac or Linux desktop. On macOS you finish each update by hand for now.

**How do I update?**
You don't have to: Cornerfloor downloads new versions by itself, with no sign-in. On Windows and Linux you restart or press a button; on macOS you open the download and drag the app over the old one. From 1.0.12 or older, download the [newest installer](https://github.com/CornerFloor/cornerfloor/releases/latest) once by hand. Your offices, desks and settings are kept.

**Is the source open?**
No, the source is private. This repository holds the downloads and documentation.

**Is it affiliated with Anthropic, OpenAI or Google?**
No. Cornerfloor is an independent project and works with those tools from the outside.

**Where do I report a bug or ask for a feature?**
Open an [issue](https://github.com/CornerFloor/cornerfloor/issues).
