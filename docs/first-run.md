# Your first office

When Cornerfloor opens for the first time, it sets up one office for you. Here's what happens and how
to get your first desk working.

## The setup screen

A short setup asks for:

- **Which agent CLI to use** — Claude Code, Codex, Antigravity or OpenCode. This becomes the default
  for new desks. Cornerfloor checks whether each one is installed and signed in.
- **Where your projects live** — the folder that holds the code you work on. Desks you hire start in a
  project under it.

You can change all of this later in **Settings**.

## The floor

After setup you see the **floor**: a pixel-art office. The **boss** sits in the corner office — it's an
agent too. Down the left is the list of desks, each with a live status:

- **Working** — the desk is busy.
- **Idle** — it finished its turn and is waiting.
- **Needs you** — it's asking a question or waiting for a permission.
- **Off** — the desk's session isn't running.

## Hiring a desk

Click **Hire a desk**. Tell Cornerfloor what the desk is for and which project folder it works in, and
it starts a fresh agent session at a new desk. Hire one desk per project or per independent piece of
work.

You can also **Bring in a session** to adopt a coding session you already started elsewhere.

## Giving work

There are two ways to get things done:

1. **Open a desk and type**, exactly like using the agent in a terminal — Cornerfloor just shows it in
   a window.
2. **Tell the boss** what you want in plain language. The boss can hand work to desks, wait for them,
   read their replies and bring you the result. This is how you run several desks at once without
   juggling windows.

## The task board

The **board** tab shows a shared to-do / in-progress / blocked / done list. The boss and the desks
update it as work moves, so you can see the state of everything at a glance.

## Keeping desks apart

A desk can work on its own **git branch** (a worktree), so two desks never trample each other's files.
Each desk has a git panel where you can see its changes and history. Merging a desk's branch into your
main branch is always your decision.

Next: [Dictation →](dictation.md)
