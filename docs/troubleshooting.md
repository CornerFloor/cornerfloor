# Troubleshooting

## "No agent found" / a desk won't start

Cornerfloor runs the agent CLI from your `PATH`. If a desk can't start:

1. Open a terminal and check the tool runs on its own, e.g. `claude --version`.
2. If it isn't found, install it and make sure its folder is on your `PATH`, then restart Cornerfloor.
3. If it runs in a terminal but not in Cornerfloor, the app may have started before the tool was
   installed — fully quit Cornerfloor and open it again so it picks up your current `PATH`.

## A desk says "Needs you"

The desk is waiting for you — usually a question or a permission prompt. Open the desk to see what it's
asking and answer it there.

## Windows SmartScreen blocks the installer

The installer isn't code-signed yet, so Windows may warn you. Choose **More info → Run anyway**. If you
prefer, check the file's checksum against the one on the release first.

## macOS says the app "cannot be opened" or "is damaged"

The macOS build isn't notarized yet. Right-click **Cornerfloor** in Applications and choose **Open**,
then **Open** again in the dialog. You only need to do this once. If macOS still refuses, make sure you
downloaded the build that matches your Mac (`arm64` for Apple silicon, `x64` for Intel).

## Dictation doesn't work

- Dictation in the installed app is **64-bit Windows only** for now.
- The first time, Cornerfloor needs to download the speech engine and model — open
  **Settings → Dictation** and start the download.
- The first load on a GPU compiles the model and can take a few minutes; later uses are fast.

## My offices and desks disappeared after updating

They shouldn't — Cornerfloor keeps your data in a separate folder that updating doesn't touch. If a new
version opens to an empty floor, don't set it up again; quit and reopen first, and
[open an issue](https://github.com/CornerFloor/cornerfloor/issues) if it persists.

## Something else

Open an [issue](https://github.com/CornerFloor/cornerfloor/issues) with your platform, the Cornerfloor
version (in **Settings**), and what you saw. Please don't include anything private from your projects.
