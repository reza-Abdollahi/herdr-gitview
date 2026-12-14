# herdr++ Gitview

![herdr++ Gitview](preview.png)

Review staged and unstaged changes inside Herdr. Gitview lists changed files,
opens syntax-highlighted diffs beside them, stages or discards files, commits,
keeps review notes and hands files to nvim. This herdr++ fork adds a Change
Diagrams button that connects the current repository or commit to
[`herdr-plus-change-diagrams`](https://github.com/reza-Abdollahi/herdr-plus/tree/main/herdr-plus-change-diagrams),
and is designed to sit beside the herdr++ Files, Edits, File Diagrams and
Session Diagrams mods.

## What you see

The Changes panel shows the branch, change totals, file count, Change Diagrams
button, tree/list toggle and history button. Selecting a file opens its diff in
a pane beside the list. The fork uses its own bundled diagram glyph, so the
button does not depend on another mod's asset path.

## How it behaves

The Change Diagrams button opens the working-tree diagram for uncommitted
changes and a commit diagram from History. Status refreshes keep the selected
file's diff synchronized without unfolding folders the person folded. Git's
fsmonitor daemon files do not trigger endless refreshes.

## Built from

This is a fork of [ChmaraX/herdr-gitview](https://github.com/ChmaraX/herdr-gitview),
which supplies the Rust engine, desktop mods, TUI plugin and installers. The
Herdr app mods live under `herdr-app/mods/`; the binary installer copies them
into the Herdr home and configures the Changes panel. See [UPSTREAM.md](UPSTREAM.md)
for the pinned source and local changes.

## Watch out

The Change Diagrams action requires `herdr-plus-change-diagrams` to be installed.
The fork's binary still needs Git and the normal Herdr app requirements. The
upstream MIT license and copyright notice remain applicable to the derived
source.

## Done when

`cargo test`, `node --test herdr-app/test/*.test.mjs`, and the Herdr app check
pass; the Changes panel shows the diagram button; and a click opens the
herdr++ Change Diagrams dialog when that companion mod is installed.
