# Camplus Wars

A browser FPS to play with friends, over direct connections between your computers.

## Play

1. Download [`Camplus Wars.html`](Camplus%20Wars.html) (open it, then use the download button at the top right).
2. Double-click it. Chrome or Edge work best.
3. One player presses **Start a game** and sends the five-letter code to the others, who type it and press **Join**.

The file always starts the newest version of the game. Keep it: there is nothing to download again by hand.

## What is in here

| File | What it is |
|---|---|
| `Camplus Wars.html` | The launcher players keep. It looks here for a newer version each time it opens. |
| `index.html` | The game itself, in one file. |
| `version.json` | The current version number and the size of `index.html`. Change both files together. |

Players' computers can see each other's IP address, so share a room code only with people you trust.

Uses three.js r128 and PeerJS 1.5.5 (MIT licence) and the Anybody font (SIL Open Font License).
