# Event host teleprompter

A teleprompter for a live concert with two hosts and about 30 segments (节目). It replaces CuePrompter, which lost formatting and line breaks on paste.

## How it is used

- One operator runs the prompter on a laptop while also running the audio mixer. Their hands and attention are limited, so keep controls large and few.
- The hosts are on stage and read from a TV connected by HDMI, set to mirror the laptop. The operator wants to see exactly what the hosts see. There was a separate TV window until 2026-12-13; the operator asked to remove it, so do not bring it back unless asked.
- The host script is written in Canva, one page per segment.
- The script is still changing, so re-importing has to stay easy. Scripts mix Chinese and English.

## Code

Everything is in `index.html`: HTML, CSS and plain JavaScript. There is no build step, no library and no server. It must keep working offline when opened as a file in Chrome.

Sections of the script, in order:

1. **Paste conversion** (`readHTML`, `build`, `readText`): turns any pasted HTML into one `<div>` per line. Styles are resolved in an isolated shadow root.
2. **File import** (`unzip`, `docxHTML`, `pptxHTML`, `autoSeg`, `readFile`): reads .docx and .pptx directly.
3. **Editor**: contenteditable, with its own undo history (`commit`, `step`).
4. **Segments** (`collect`, `rows`, `setCut`): a line with class `seg` starts a segment. `data-cut` marks it as skipped.
5. **Saved scripts**: localStorage key `prompter.scripts`. Settings are in `prompter.settings`. Keep these keys and their shape readable, because people have saved scripts.
6. **Live prompter** (`goSeg`, `play`, `frame`, `main`, keyboard handling).
7. **Script export** (`exportHTML`, `readExport`): saves the open script as a readable `.html` page. `#script` holds the lines, and a `teleprompter-script` meta tag holds the name, position and settings. `readExport` restores them exactly, without going through `readHTML`.

## Things that are easy to break

- The TV mirrors the laptop, so the hosts see every control. `wake` hides the controls while playing and during a black screen. Call `tick()` before changing the position or the speed.
- Canva PPTX files can store text boxes out of order, so they are sorted by position. Canva also shrinks body text per page, so body size is measured per page and heading size across the file.
- Black, white and grey text takes the prompter's own color. Other colors are kept, and lightened only as needed to be readable.
- Pasted and imported HTML must stay sanitized. `readExport` lets only listed tags, classes and styles through, so new kinds of formatting must be added to `TAGS` or `PROPS` or they are lost on re-import.
- Opened as a file, the page must not depend on claude.ai. Anything that does (such as the `downloads` capability) applies only when `LOCAL` is false.

- Several tabs share one saved list. `flushSave` merges with storage and writes only what its own tab changed, using `dirty`, `gone` and each script's `rev`. Anything that changes a script must add its id to `dirty`. Text that is live is never replaced by another tab's edits until the operator exits.
- `noLoad` keeps pasted CSS from loading anything from the network.

## Published copy

There is also a private online copy on claude.ai. Its address and update steps are in `CLAUDE.local.md`, which git ignores. This repository is meant to be public: keep private links, real scripts and people's details out of it.

- Full screen is blocked inside the published page. Opening `index.html` as a file avoids that and the claude.ai bar. The “Save offline copy” feature was removed on 2026-12-16 at the operator's request, so do not bring it back unless asked.

## Status on 2026-12-16

Tested: simulated pastes from Word, Google Docs and web pages; a small made-up .docx; Canva's PPTX structure; live controls; exporting a script and importing it again, as a new script and over an edited one; editing in two tabs; number jump with Chinese numerals; a slide that starts with a table.

Not tested yet:

- A real .docx from Word or Google Docs
- Importing the real Canva file through the Import button
- A real TV with mirroring, and running the mixer on the same laptop while mirrored
