# Waste to Waste Management

A browser game about water and waste management. A town's river is nearly dead, and the player clears 25 levels to bring it back. The river at the bottom of the screen gets clearer or dirtier with every decision.

Playable in English and Hindi, on phone or computer.

## The three jobs

The levels take turns between three jobs, and each one gets faster.

| Job | Levels | Easiest | Hardest |
|---|---|---|---|
| Sort waste into wet, dry, sanitary and special care bins | 1, 4, 7 ... 25 | 9 seconds per item | 2.6 seconds per item |
| Turn sewer pipes to link homes to the treatment plant | 2, 5, 8 ... 23 | 1 home, 60 seconds | 4 homes, 75 seconds |
| Switch on the right treatment tanks for each water sample | 3, 6, 9 ... 24 | 40 seconds per sample | 9 seconds per sample |

Each level gives 3 chances. Losing all three, or running out of time on the pipes, fails the mission. Players can retry any level, and finishing without mistakes earns 3 stars. Progress is saved in the browser.

## Play

Open `index.html` in any modern browser. There is nothing to install or build. Fonts load from the internet, and the game still works without them.

Controls: mouse, touch or keyboard. Keys 1 to 4 pick a bin when sorting. The "No timer" button removes the time pressure.

## Host it free on GitHub Pages

1. Put `index.html` and `README.md` in the main folder of a public repository.
2. Open **Settings**, then **Pages**.
3. Under **Branch**, choose `main` and `/ (root)`, then save.
4. After a minute or two the game is live at `https://USERNAME.github.io/REPOSITORY/`.

## What is simplified

- The four waste streams follow India's Solid Waste Management Rules, 2026, in force since 1 April 2026.
- Real treatment plants run their stages continuously. The game lets you switch them per sample, to show what each stage does.
- River health is a game score, not a scientific water quality index.

## Changing the game

Everything is in `index.html`. Text is in `T`, waste items in `ITEMS`, and water samples in `SAMPLES`. Level speeds are in `travel`, `STREETS` and `sampleTime`. Each text entry is written as `[English, Hindi]`.

Source for the waste streams: [Press Information Bureau, 28 January 2026](https://pib.gov.in/PressReleasePage.aspx?PRID=2219676)
