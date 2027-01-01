# Updates & GitHub

## Updates come by themselves

Cornerfloor looks for a new version on the
[Releases page](https://github.com/CornerFloor/cornerfloor/releases/latest) shortly after it starts and
every few hours. You don't sign in, and there is nothing to set up. To look right away, open
**Settings → Updates** and press **Check now**. The same page has a switch to stop it looking by itself.

| Your copy | What happens |
|---|---|
| **Windows** | Downloads in the background. Installs when you restart Cornerfloor. |
| **macOS** | Downloads the new `.dmg` into Downloads and tells you. You open it and drag the app over the old one. |
| **Linux, AppImage** | Downloads in the background. Replaces itself when you restart Cornerfloor. |
| **Linux, `.deb`** | Downloads in the background. Press **Restart to update** and type your password. |

On macOS the last step is yours because the app isn't signed with an Apple certificate yet, and macOS
doesn't let an unsigned app replace itself.

Your offices, desks and settings are kept. They live in a separate data folder that updating doesn't
touch. What changed in each version is in the [changelog](../CHANGELOG.md).

## If you have version 1.0.12 or older

Those versions looked for updates somewhere else, so they won't find new ones. Download the newest
installer from the [Releases page](https://github.com/CornerFloor/cornerfloor/releases/latest) and run
it over your copy, **once**. Your offices, desks and settings stay. After that, updates come by
themselves.

Your version is in **Settings → Updates**.

## The warning on first start

The installers aren't code-signed yet, so your computer doesn't know who made them.

- **Windows** may show a blue window, "Windows protected your PC", with "Unknown publisher". Choose
  **More info → Run anyway**.
- **macOS** refuses the first start. Open **System Settings → Privacy & Security**, scroll down and
  choose **Open Anyway**.

Only do this for a file you downloaded from the Releases page above.

Cornerfloor compares every update with the checksum published in the release and doesn't install a file
that differs.

## Connecting GitHub (optional)

This has nothing to do with updates. Cornerfloor has a **Git panel** for each desk. With a GitHub
account connected, it lists pull requests and issues, and you can push a branch, open a pull request or
post a comment from there.

To connect, open **Settings → Code hosting** and **Sign in with GitHub**. You'll get a short code to enter on
github.com, and you authorize Cornerfloor once. Then you choose which repositories it may use, or none
at all. Sign out any time from the same screen.

This is optional. Without it you don't get the GitHub lists and buttons.

### What the connection can and can't do

- It can only reach the repositories **you** choose.
- Cornerfloor pushes a branch, opens a pull request or posts a comment with this sign-in only when you
  press a button.
- Signing out in **Settings → Code hosting** removes the sign-in from this computer. To take away
  Cornerfloor's access altogether, revoke it on github.com under **Settings → Applications**.

Next: [Troubleshooting →](troubleshooting.md)
