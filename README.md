# Claude, Kindly Explained

A warm, plain-English guide to Claude for older readers. Everything lives in `index.html`: one file, no build step.

## Adding a lesson

Copy any `<article class="lesson">` block in `index.html`, give it the next id (`l8`, `l9`, ...) and set:

- `data-group`: which heading the card sits under (a new name makes a new group)
- `data-icon`: one of `chat`, `tag`, `plan`, `redo`, `fresh`, `check`, `lock`, `phone`, `letter`, `trip`, `paper`, `family`, `shield`
- `data-teaser`: the one-line blurb on the card

The card, the Previous/Next buttons and the checkmark come with it automatically. Groups appear in the order their first lesson appears in the file.

## Notes

- Lesson checkmarks are saved in the reader's own browser (localStorage), so they stay on that device only.
- The fridge sheet prints alone on one Letter page when the reader prints with Ctrl/Cmd+P.
