# Gridiron game tracker

A play-by-play tracker for the tabletop football game Second Season. Use it to keep score, track the ball and the clock, follow stats during a game, and make a box score afterward. It runs in a web browser, with nothing to install and no account.

This is an independent, fan-made tool. It is not affiliated with the makers of Second Season. Version 0.28.0 is a test version.

## Open it

Open the page your host gave you (for GitHub Pages it looks like `https://yourname.github.io/reponame/`). It works on a computer, tablet or phone. You need an internet connection the first time, to load the fonts.

## Where your data lives

Everything is saved in your own browser on your own device. There is no server and no shared database, so nobody else can see your games and you can't see theirs.

Because of that:
- Clearing your browser data, or using a private window, erases your games and teams.
- A game started on one device won't appear on another.
- Use the file save buttons to keep backups (see Backups below).

## Starting a game

1. On the Home screen, start a new game.
2. Pick the two teams. You can type names, colors and logos, or import a franchise and season from the dropdowns, which also give a Pro Football Reference link.
3. Do the coin toss and kickoff when the app asks. It walks you through each step.
4. After each play, use the play buttons to record what happened. The app updates the down, distance, ball position, clock, score and stats.

The Game tools button (in the game screen) holds the Home button, play history, game check, mode switching and other options.

## Two ways to play

**Full detail** records every play with yard lines, players, penalties, and so on, and builds full player stats and a box score.

**Express** is for the faster version of the game. You track zones instead of yard lines, and the app keeps team totals and a drive-by-drive summary instead of player stats. It has a dice tray, and these keyboard shortcuts:

| Key | What it does |
| --- | --- |
| D | Roll 2d6 plus the defense value (plain 2d6 if none) |
| S | Roll 2d6 |
| 1 to 9 | Enter a zone gain |
| 0 | No gain or incomplete |
| B or Esc | Back |

Zone 1 is the zone nearest the offense's own goal line, and zone 8 is the one nearest the end zone it is attacking. A "quiet dice" option turns off the dice animation (in the dice tray and in Settings).

**Switching between them in the middle of a game:** open Game tools between plays and choose the mode.
- Full detail to Express: the yard line becomes the matching zone, and it is 1st down. The clock rounds to the nearest 30 seconds.
- Express to full detail: the app shows the dice rule for your zone. Type your roll, type a yard line yourself, or let the app roll. The game then continues from that spot on 1st down.

These follow the Second Season to Express conversion guide.

## Safety net

- The game saves itself after every play.
- **Play history** lets you rewind to an earlier play.
- **Check game** looks over the game for things that don't add up.
- A save reminder appears at the end of each quarter.

## Box scores

Open the box score from the game screen. It includes scoring by quarter, team stats, a by-half table, drive tables and a drive chart, and player stats in full detail games. You can save it as a PDF, with or without the play-by-play, in a plain or full-color style.

## Tournaments and teams

- Build postseason tournaments from the Home screen, in several bracket formats.
- Keep a team library with logos, colors and end zone text, and reuse the teams in any game.
- A game already in progress can be attached to a tournament match with "Use game in progress", if the team names match. When the game ends, the result goes into the bracket.

## Backups

Use the save buttons to download files:
- **Game file:** one game, which you can open again later from the Home screen.
- **Teams and tournament files:** your team library and tournaments.
- **Box score PDF.**

Downloads go to your browser's usual downloads folder. Keep a game file or two somewhere safe if a game matters to you.

## Settings

Open Settings from the Home screen for the theme (follows your device, or choose light or dark), quiet dice, and PDF style. Folder saving is only available in the Claude desktop app, not in the web version.

## What's new

The app shows a short "What's new" note once after each update.

## Known limits

- Not every rule of Second Season is built in. If something doesn't match your table, record what really happened and use Play history to fix mistakes.
- The Fast Drive Football mode is not built yet.
- This is a test version and may have rough spots. Bug reports are welcome. Say what you did, what you expected, and what happened.

## Putting your own copy on GitHub Pages

1. Make a new repository on GitHub.
2. Upload `index.html` (and this README) to it.
3. In the repository, open Settings, then Pages, and set the source to the main branch.
4. After a minute, the page address appears there. Share that link.
