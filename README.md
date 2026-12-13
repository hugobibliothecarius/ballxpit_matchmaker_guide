# BALL x PIT Matchmaker’s Guide

An unofficial guide to character matches in [BALL x PIT](https://www.ballxpit.com/), a game developed by Kenny Sun and published by Devolver Digital.

The guide is available at [hugobernier.info/ballxpit_matchmaker_guide](https://hugobernier.info/ballxpit_matchmaker_guide/).

## Features

- Recommended matches for each character, rated from Good to Top pick
- Solo runs
- Evolutions, balls and passives for each match, in order of interest
- Options to avoid
- Filters by platform, by character and for the Risen Ballbylon expansion

Each visit starts with all platforms, the expansion included and a solo run. The browser keeps only the character filter.

## Files

| File | Content |
| --- | --- |
| `index.html` | Page structure, style and script |
| `data.json` | Game data and match ratings |
| `logo.svg` | Logo and browser icon |
| `fonts/` | Jersey 10 font and its license |
| `AI-DECLARATION.md` | Generative AI use statement |

## Data

The data matches game version 1.308. After a game update, only `data.json` changes.

Each match is rated from 1 to 10. The page lists matches rated 6 or more. The rating considers whether the starting balls form an evolution, and whether the two abilities support or conflict with each other.

Each evolution is also rated from 1 to 10, from its effect as described in the sources. This rating orders the evolutions of a solo run. It measures each evolution on its own, without its synergies. It adds five criteria to a base of 1, and stays between 1 and 10:

| Criterion | Points |
| --- | --- |
| Reach | 0 for one enemy, 1 for a line or up to 3 enemies, 2 for an area or up to 8 enemies, 3 for a full row and column, the line of sight or the whole screen |
| Damage | Largest figure per hit or per second, at maximum stacks: 0 for none, 1 for up to 30 or no figure, 2 for 31 to 100 or a multiplier of 2× or more, 3 for over 100, an instant kill or a share of current health |
| Extra balls | 0 for none, 1 for one per trigger, 2 for two or more per trigger, 3 for extra balls that create more balls |
| Control and survival | 1 point per effect type, up to 2: slow, freeze, blind, charm or berserk, knock-up or petrify, more damage taken, healing, weaker enemy attacks |
| Reliability | 0 for every hit, a continuous or a periodic effect. −1 for a chance of 10% to 49%, a cooldown of 3 to 9 s, self-destruction, or an effect after several hits or stacks. −2 for a chance under 10% or a cooldown of 10 s or more |

## Local preview

The page loads `data.json`, so it needs a web server. In the project folder, run `python3 -m http.server`, then open `http://localhost:8000`.

## License

`data.json` adapts content from the BALL x PIT Wiki. Like the wiki, it is released under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). The Jersey 10 font, by Sarah Cadigan-Fried, is released under the SIL Open Font License 1.1. The rest of the project is released under the [MIT License](LICENSE).

BALL x PIT and its content belong to their owners. This guide is not affiliated with Kenny Sun or Devolver Digital.

## Sources

Game data is adapted from the BALL x PIT Wiki, available under CC BY-SA 4.0. dood.gg and Dexerto cover the Risen Ballbylon expansion. The Reddit post documents the match of The Falconer and The Empty Nester.

- [BALL x PIT Wiki](https://ballxpit.wiki.gg/): Characters, Balls, Passives and Matchmaker pages
- [dood.gg, BALL x PIT database](https://dood.gg/en/ball-x-pit/)
- [Dexerto, “All Ball x Pit Evolutions: Full combination list”](https://www.dexerto.com/wikis/ball-x-pit/all-evolution-recipes-combinations/)
- [Remote-Sky75, “"Best" Falconer (w/ The Empty Nest) Build - 5k+ NG9”, r/BALLxPIT on Reddit](https://www.reddit.com/r/BALLxPIT/comments/1r5yeih/best_falconerw_the_empty_nest_build_5k_ng9/)
