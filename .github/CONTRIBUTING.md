# Contributing to the GDMP Creators docs

Thank you for helping. Small fixes are as welcome as new pages.

## The quick way

1. On the docs site, press **Edit this page on GitHub** at the bottom of the page (or open the file here).
2. Press the pencil, make your change, and **Propose changes**.
3. GitHub opens a pull request. We read it, may suggest changes, and merge it. The site picks it up on its next build.

## How we write

- **Plain words, short sentences.** Many creators are new to code, and many read English as a second language.
- **Say what the player or creator sees and does**, not how GDMP works inside.
- **Show it.** A short example (a Studio object, a few lines of script) beats a paragraph.
- **Be exact.** Names of buttons, menus and `gdmp` calls exactly as they appear. If you are not sure something is true,
  say so in the pull request: we check.
- British spelling (*colour*, *behaviour*), like the rest of the docs.

## Pages

- Front matter: every page starts with a `title` and a one-line `description`.
- Headings start at `##` (the title is the page's `#`).
- Links to other pages are site paths: `[Zones](/studio/zones/)`.
- Notes and tips: `:::note`, `:::tip`, `:::caution` blocks.

### Pictures and clips

- Screenshots go in `_assets/shots/` (PNG), linked from a page with a relative path:
  `![What the picture shows](../_assets/shots/my-shot.png)`. Always write a real description in the brackets.
- Clips go in `_media/` as MP4 (H.264, 16:9, no sound, a few seconds, under about 1 MB) with a JPG poster of the same
  name. In an `.mdx` page:

  ```mdx
  import Clip from '../../../components/Clip.astro';

  <Clip src="/media/my-clip.mp4" poster="/media/my-clip.jpg" caption="What the clip shows." />
  ```

- **No personal information** in pictures or clips: no real account names, e-mail addresses, Discord names, file paths
  with your name, or other people's names. Crop it out or use a test account.
- Only Geometry Dash footage of GDMP, and art you made or may share. Follow the
  [asset guidelines](../publish/asset-guidelines.md).

### The API reference

The pages in `reference/` are made from GDMP's API specification by the GDMP team, and regenerated when the API
changes. Fixes are welcome here all the same: we carry them into the specification so they stay.

## What we can't take

- Anything about cheating, mods that give an advantage, or getting around GDMP's game check.
- Copies of other sites' documentation or of Geometry Dash's assets.
- Pages about features that don't exist yet (open an issue to suggest one instead).
