# Split the Game

A small 3D browser game about the pub challenge of "splitting the G": take one gulp of stout and stop so the line between the stout and the head lands exactly across the middle of the G on the glass.

## Play

Open `index.html` in a modern browser. There is no build step. Three.js and the fonts load from public CDNs.

To host it, turn on **GitHub Pages** for this repo (Settings → Pages → deploy from the default branch, root folder).

## How it works

- Wait for the pint to settle.
- **Press and hold** (mouse, touch or Space) to tilt the glass and drink. Let go to stop.
- The glass keeps pouring a little while it comes back down, so let go slightly early.
- One gulp per pint, 5 pints per round.

## Scoring

| Result | Points |
| --- | --- |
| Split the G (within 2.5 mm of the middle) | 100 |
| Close to the middle | up to 90, dropping with distance |
| Way off, or drank the whole pint | 0 |

Your best round total is saved in your browser.

## Tech

- One `index.html`: Three.js r160 via an import map, plus vanilla JS and CSS.
- The stout surface is drawn with world-space clipping planes, so it stays level while the glass tilts.
- Drinking removes volume, not height. The glass widens toward the top, so the line falls more slowly up high.
