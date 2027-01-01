# Changelog

Notable changes in each public release. Newest first.

Each entry on the [Releases page](https://github.com/CornerFloor/cornerfloor/releases) has the
installer to download.

## 1.0.15

**Fixed**
- Picking an answer in Messages works when the question is taller or wider than the desk's terminal. Before, it was refused.
- Text typed in a terminal and then deleted no longer blocks answering from Messages.
- When an answer cannot be sent, the message says what to do.

## 1.0.14

New since 1.0.10, the last public version.

**More places**
- **Linux**, as a `.deb` and an AppImage.
- **Phone messages** through Telegram, Slack or Discord: desks' questions and errors reach you, and you can answer.
- **A page for your phone's browser**, on your home network, that shows your desks and the board. Off until you switch it on; each device is paired with a code, and answering is a separate switch.
- **Hindi.** Machine-written and not yet checked by a Hindi reader, so it is only used if you choose it.

**More ways to work**
- **More coding tools as desks**, with 14 ready-made choices, or add your own.
- **Rules that start work:** new issues, failed builds and other events can become a proposal on the board.
- **Another desk can check finished work** against criteria you agreed, and two or three desks can try the same task so you pick the best.
- **At a usage limit,** a desk can hand its work to another desk or change engine.
- **Morning brief, replay of the last hours, and reports** with CSV.
- **Memory:** desks can keep notes for each other, and you can read, edit and delete them. Off until you switch it on.
- **A list of tools** to give to desks, with keys kept by the app.
- **GitLab, Bitbucket, Gitea, Forgejo and Azure DevOps** beside GitHub.
- **Desks on another computer (Linux or Mac) over SSH**, for some of the added coding tools. Not for Claude Code or Codex yet.

**Daily use**
- See a web page from a server on your computer beside the desk and pick a part of it to talk about.
- Edit a text file, see a document before and after, and find text in a desk's terminal.
- Put a picture of a window into a message, open a desk in its own window, and hide names and money while presenting.
- Due dates and projects on the board, and a clean-up for worktrees that are merged.
- Desks cut off by a restart keep their waiting messages, and wait for you to press Carry on.

**Fixed**
- Messages are no longer typed into a menu or a permission question.
- If a desk ends before it took a message, Cornerfloor tells you and you choose whether to send it again.
- Halt holds for the whole turn, and a click on Halt always counts.
- Removing a worktree no longer empties folders it only links to.

## 1.0.10: first public release

The first build available here. What Cornerfloor does today:

- **One window for many agents.** Run several coding-agent sessions side by side, each at its own desk,
  with a live status for every one (working, idle, needs you, off).
- **A boss desk** that hands work to other desks, waits for them and brings you the results.
- **A shared task board** — to do, in progress, blocked, done — kept up to date as work moves.
- **Per-desk git branches** so desks don't trample each other, with a git panel to review changes
  before you merge.
- **Several offices**, each its own team, seen together from a headquarters view, in 13 visual styles.
- **Local dictation** — talk instead of type; speech is transcribed on your own machine.
- **Works with** Claude Code, Codex and Antigravity (OpenCode is experimental).
- **Windows and macOS** builds. Windows is the most tested; macOS updates are a manual download for now.

---

*Dates and version numbers appear on each release as it's published.*
