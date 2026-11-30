# Node Atlas source guide

- [Overview, public discovery and local preview](../README.md)
- [Agent and ownership guidance](../AGENTS.md)
- [Static page](../index.html)
- [Embedded-node selection](../script.js)
- [Graph presentation](../dash-graph.js)
- [Board presentation](../kanban-boards.js)

The Atlas is a static prototype. Embedded pages and rendered counts describe
the packaged directory snapshot. The `health` file is a static response and
does not establish that any linked node is running.

## Static architecture

[`index.html`](../index.html), [`styles.css`](../styles.css), and
[`script.js`](../script.js) define the brochure shell and embedded node
selection. The `nodes/` directory holds packaged node surfaces, and `assets/`
holds their curated media. Follow the linked owner repository for capability
changes. Changes to an embedded snapshot affect only the Atlas presentation.

## Preview and publication

Use the README’s loopback preview command with Python 3 and stop it with Ctrl-C.
The root site has no build step. Check relative links and run `git diff --check`
for documentation changes. For a page or asset change, inspect the affected
tabs, frames and media paths in the preview.

Keep credentials, private source payloads, runtime logs and raw memory exports
out of this tree. Preserve attribution and applicable license terms for
embedded upstream materials. A source-branch update is distinct from
deploying GitHub Pages.
