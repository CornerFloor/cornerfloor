# Dictation

You can talk instead of type. A microphone button sits in the boss bar, in Messages, and in each
desk's message box.

## Using it

- **Click the mic** to start, click again to stop, **or**
- **Hold `Ctrl` + `Space`** while you talk.

The words land at your cursor. Dictation never sends your text for you and never types into a running
terminal on its own — you always see the words first and press enter yourself.

## Everything stays on your computer

Speech is transcribed **on your own machine**. Nothing is uploaded. Cornerfloor uses the Whisper
large-v3-turbo model running locally, on an Intel GPU if you have one, otherwise on the CPU (slower).

## The one-time download

The speech engine and model aren't bundled with the installer (they're large). The first time you use
dictation — from the mic, or from **Settings → Dictation** — Cornerfloor offers a single download of
the engine (about 94 MB) and the model (about 828 MB) into its data folder. Each file is checked
against a known checksum as it downloads.

## Notes

- Dictation in the installed app is **64-bit Windows only** for now.
- The first time the model loads on a GPU it compiles, which takes a few minutes. After that it's
  fast. The model is unloaded automatically after 10 minutes of not dictating, to free memory.

Next: [Updates & GitHub →](updates.md)
