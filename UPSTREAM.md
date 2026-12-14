# Upstream and local changes

This fork is derived from [ChmaraX/herdr-gitview](https://github.com/ChmaraX/herdr-gitview),
upstream commit `ec167de276ce591a041a460c39027fcf7e0c73cd` (MIT License,
Copyright (c) 2026 Adam Chmara).

## Local changes

- Adds the Change Diagrams button to the gitview files and commit headers.
- Opens `herdr-plus-change-diagrams` with the current repository or commit context.
- Bundles the diagram glyph so the button does not depend on another mod's asset path.
- Preserves tree folds while refreshed status data follows the file shown in the diff.
- Ignores Git's fsmonitor daemon files when deciding whether a repository watch needs a refresh.

The upstream MIT license and copyright notice remain in `LICENSE`. The local
changes are Copyright (c) 2026 Reza Abdollahi and are released under the same
MIT License.
