# Atlas

Draw product strategy in plain text. Start with one question, test different outcomes, or connect nine diagrams into a brief someone can read offline.

[Try Atlas](https://tools.matthewgarner.me/atlas/) · [Explore a strategy brief](https://tools.matthewgarner.me/atlas/#lantern) · [Download 0.4.0](https://github.com/MatthewGarner/atlas/releases/tag/0.4.0)

<p align="center">
  <img width="34%" src="images/why.png" alt="An opportunity tree connects returning readers to private circles and chapter recaps.">
  <img width="34%" src="images/decision.png" alt="A decision tree compares a £12,000 pilot with staying solo.">
  <img width="29%" src="images/roadmap.png" alt="A roadmap shows how the pilot result changes the work for Product and Trust.">
</p>

## Try a real decision

The fictional team at Lantern needs to decide whether reading with friends will bring readers back. Open the [interactive HTML](https://github.com/MatthewGarner/atlas/releases/download/0.4.0/Atlas-reading.html) in a browser and go to **What changes if the pilot fails?** Choose **Explore outcomes** and **Try no**. Watch recaps enter the plan. Trial answers stay out of the authored source.

The [editable Markdown](examples/Lantern.md) carries the same figures. They cover opportunities, assumptions, decision paths, roadmaps, timelines, decision trees, Wardley maps, portfolio bets and business cases. Use any one on its own.

## In Obsidian

1. Unzip [Atlas Figures](https://github.com/MatthewGarner/atlas/releases/download/0.4.0/Atlas-Obsidian-0.4.0.zip). Copy the whole `atlas-figures` folder into `.obsidian/plugins/` in your chosen vault.
2. Reload Obsidian and enable **Atlas Figures** in Community plugins.
3. Open [the sample note](https://github.com/MatthewGarner/atlas/releases/download/0.4.0/Atlas-reading.md) in Reading view or paste this block into a note.

````markdown
```atlas map id=assumptions
title: What has to be true?
preset: assumptions
palette: tide
Readers want company @ 19,88
Invites feel welcome @ 65,79
Small groups last @ 35,43
```
````

In Live Preview, put the cursor inside a block to edit its source. In Reading view, choose **Explore positions** to try a move without rewriting the note. [See the phone layout in Obsidian](images/obsidian.png).

## In an app or script

[Download the package](https://github.com/MatthewGarner/atlas/releases/download/0.4.0/tools-lab-atlas-0.4.0.tgz) and the sample Markdown to the same directory. With Node 24 and npm, run

```sh
npm install --offline --ignore-scripts --no-fund --no-audit ./tools-lab-atlas-0.4.0.tgz
./node_modules/.bin/atlas check --today 2027-01-05 < Atlas-reading.md
./node_modules/.bin/atlas svg --figure map --article --width 375 < Atlas-reading.md > map.svg
```

The versioned API loads one renderer at a time.

```js
import {readFileSync} from 'node:fs';
import {blocks, load} from '@tools-lab/atlas/v1';

const note = readFileSync('Atlas-reading.md', 'utf8');
const map = blocks(note).find(figure => figure.id === 'map');
const engine = await load(map.tool);
const styled = engine.withBrand(map, {palette: 'tide', 'display-font': 'Georgia'});
const {svg} = engine.render(styled, {article: true, width: 375});
```

For other Markdown hosts, [download the browser module](https://github.com/MatthewGarner/atlas/releases/download/0.4.0/Atlas-browser-0.4.0.zip) or use the package’s `/markdown` entry. Both work offline.

[API and examples](https://github.com/MatthewGarner/tools/blob/8bc1c1146fcfef249a2cce24f0a3d4f15ee4f573/dev/atlas-package/README.md) · [Guarded edits for agents](https://github.com/MatthewGarner/tools/blob/8bc1c1146fcfef249a2cce24f0a3d4f15ee4f573/dev/atlas-package/AGENTS-API.md) · [DSL reference](https://github.com/MatthewGarner/tools/blob/8bc1c1146fcfef249a2cce24f0a3d4f15ee4f573/atlas/REFERENCE.md)

## Bring your own style

In the [editor](https://tools.matthewgarner.me/atlas/), choose **Design → Type & colour** to preview light and dark paper, apply a profile to one figure or the whole brief, or save a reusable style file. [See the controls](images/figure-style.png). Colour settings and local font names travel in the source. Missing local faces fall back to bundled fonts in reading views. Use PNG for an exact visual copy.

## How releases work

This repository publishes the downloads, example and compatibility files. Development stays in [Tools](https://github.com/MatthewGarner/tools/tree/8bc1c1146fcfef249a2cce24f0a3d4f15ee4f573/atlas). [SOURCE](SOURCE) pins the commit for this edition. The [release check](.github/workflows/verify.yml) rebuilds the artifacts and runs the CLI in a separate offline consumer.

To rebuild, check out that commit of Tools, run `npm ci --prefix dev/atlas-markdown` and then `node dev/atlas-package/release.mjs` with Node 24, npm and zip. The downloads include SHA-256 checksums and the licences for the bundled typefaces.
