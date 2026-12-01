# Seam

A fast, local notes app for Windows and Mac where tasks are lines inside your notes. Today, Tasks and the board are views of what you wrote, so a to-do never leaves the note it came from.

**Website:** the landing page lives in [`site/`](site/) and is deployed on Vercel.
**Download:** [latest release](https://github.com/joy-deb-nath/seam/releases/latest): Windows 10 and 11 (64-bit), and macOS 11 or later (one .dmg for Apple silicon and Intel).

Neither build is signed by Microsoft or notarized by Apple yet. On Windows, SmartScreen may warn on first run: click **More info**, then **Run anyway**. On a Mac, the first open is blocked: go to **System Settings → Privacy & Security** and click **Open Anyway**.

## This repo

- `site/`: the landing page, plain HTML and CSS with no build step.
- `vercel.json`: tells Vercel to serve `site/` as is.
- Releases: each version's installer is attached to a GitHub release, and the page links straight to it.

The app's source code is private.

Designed and built by Joy Deb Nath.
