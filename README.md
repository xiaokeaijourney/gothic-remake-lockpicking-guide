# Gothic 1 Remake Lockpicking: A Practical Player Guide

This guide explains how to map a lock safely and follow a solution in the Gothic 1 Remake. It is written for players who want to keep the minigame and avoid mods or fixed-code lists.

## The puzzle in brief

A lock has 3–7 moving plates. Each pin can sit in one of seven positions, and position 4 is the target. Moving one plate can also move other plates in the same or opposite direction. A move that would push a pin past position 1 or 7 can bend the pick.

There is no universal move sequence: two locks with the same number of plates can have different starting positions and plate links.

## Map a lock without losing the state

1. Make a save before testing.
2. Count the plates from front to back. Keep that numbering consistent in the game and in your notes.
3. Record each pin's current position from 1 to 7.
4. Reload the same save before testing each plate. Select one plate, press A or D once, and write down every pin's new position.
5. If the selected key would push a pin past an edge, reload and test the opposite key instead.
6. Repeat until each plate has one recorded test. These observations show which other plates move with it and in which direction.

A fresh reload matters: testing the next plate from a changed state can make the recorded link wrong.

## Check a solution before following it

Enter the plate count, starting positions, and one test row per plate in the [free browser solver](https://gothiclockpicking.com/). Use its expected-state preview to check the first move. If the game state does not match, stop and check the plate numbering, starting positions, and the row you tested. Do not continue with a mismatched map.

The solver provides A/D key presses. In the game, A moves the selected plate left, D moves it right, and W/S selects another plate. Save again before following a long route.

## Worked example

For a six-plate lock starting at 3, 5, 4, 4, 4, 4, suppose only plate 1 affects another plate, and plate 2 moves in the opposite direction. Press A once on plate 1: pin 1 moves from 3 to 4, and pin 2 moves from 5 to 4. The other four pins already sit at 4, so the lock is solved.

This is a small example of why the observed links matter more than a code copied from a different chest.

## Known locks and troubleshooting

For an untrained character, compare the lock name and starting pins with the [lock directory](https://gothiclockpicking.com/locks/). A matching name alone is not enough if the pin layout differs. If a move in the game does not match the preview, reload and map that plate again.

The tool calculates moves in your browser and does not read game saves or control the game. Share links contain the lock settings, so share them only when you are comfortable making those settings visible to anyone with the URL. See the [privacy details](https://gothiclockpicking.com/privacy/).

Fan-made player resource. It is not affiliated with or endorsed by Alkimia Interactive or THQ Nordic.
