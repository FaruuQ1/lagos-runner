# Lagos Runner

Lagos Runner is a browser game about Tunde, who is late and is trying to catch the last danfo leaving Oshodi. You run through the districts, dodge danfo buses, leap over market stalls, clear road barriers, and grab gold coins on the way home.

It is made for anyone who wants a quick game in the browser with no install and no account. You can play with a keyboard or with touch controls on a phone.

## Play it

Play the live game here: https://faruuq1.github.io/lagos-runner/

Press Enter to start the run. Use the left and right arrow keys or the A and D keys to change lane. Use the up arrow, the W key, or the space bar to jump. Use the down arrow or the S key to slide. Press P to pause. On a phone, swipe left or right to change lane, swipe up to jump, and swipe down to slide. The on screen buttons work too.

## What happens in the game

1. A danfo bus fills its lane, so you must change lane to pass it.
2. A market stall is low, so you jump over it.
3. A road barrier can be cleared by sliding under it or jumping over it.
4. A gold coin adds to your score when you run through it.
5. A keke comes fast, so you need to listen for the horn and move in time.
6. Power orbs can give you a magnet, a shield, or double score for a short time.
7. Clean passes build your combo, and rain showers can pay bonus score and coins.
8. Route boards and haggle boards reward the choice you make while you run.

## How it is built

The whole game lives in one file called `index.html` in this repository. The page holds the game screen, the controls, the settings, and the accessibility options. There is no build step and there are no packages to install.

## Run it yourself

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Press Enter and start running.

You can also serve the folder with any static file server if you prefer to open it through a local address.

## Proof and status

The live page above is published from the main branch of this repository through GitHub Pages, and the page title and controls were checked against that live page when this README was prepared. The repository holds the game file and this README. There is no test suite in the repository, so gameplay should be checked by playing a full run in the browser and on a phone before any new version is shared.

## Honest limits

The game needs a browser that can run modern JavaScript and draw the game scene smoothly. A slow phone may drop frames during busy scenes. Your score and settings stay in your browser, because the game has no account system and no server of its own.

## Credits

The runner model is “Mannequin Man” by vinish.dev under CC BY 4.0. The danfo side mural is an AI generated artwork texture made for this game. The game itself was built by Faruq Hassan.

## Licence

Copyright Faruq Hassan. No permission is given to copy, reuse, modify, or sell the code or artwork in this repository, apart from the credited runner model, which keeps its own CC BY 4.0 terms. Please ask Faruq Hassan first if you want to use any part of it.
