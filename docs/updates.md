# Updates & GitHub

## Keeping Cornerfloor up to date

The simplest way to update is to download the newest installer from the
[Releases page](https://github.com/CornerFloor/cornerfloor/releases/latest) and run it. On Windows it
replaces your current version in place; on macOS you drag the new app over the old one. Your offices,
desks and settings are kept — they live in a separate data folder that updating doesn't touch.

Each release has short notes describing what changed. The full list is in the
[changelog](../CHANGELOG.md).

## Connecting GitHub (optional)

Cornerfloor has a **Git drawer** on each desk. Connecting a GitHub account lets a desk push a branch,
open a pull request or leave a comment — with one click, from the app.

To connect, open **Settings → GitHub** and **Sign in with GitHub**. You'll get a short code to enter on
github.com, and you authorize Cornerfloor once. You can choose exactly which repositories it may touch,
or none at all. Sign out any time from the same screen.

This is entirely optional. Cornerfloor works fully without it — you just won't have the one-click Git
actions on a desk.

### What the connection can and can't do

- It can only reach repositories **you** choose when you authorize it.
- It never acts on its own — a desk pushes or opens a pull request only when you tell it to.
- You can revoke it from **Settings → GitHub**, or from your GitHub account's
  **Settings → Applications**, at any time.

Next: [Troubleshooting →](troubleshooting.md)
