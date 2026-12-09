# Changelog

## [1.1.14] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.1.13] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Content no longer uses characters or works under trademark or current
  copyright (cartoon, comic, film, TV, video-game and toy franchises, Le Petit
  Prince) nor Guy Fawkes. About 117 English and 106 French "pop" pairs, 41
  English and 72 French "kids" pairs and 36 places were replaced with
  public-domain stories, fables, nursery rhymes, myths, real performers and
  athletes, art forms and traditional games. Pair and place counts are
  unchanged (within one); seeded picks (daily challenge, duo codes) may differ
  from the previous version.

## [1.1.12] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.1.11] - 2026-12-09

### Fixed
- The countdown reads the clock instead of counting ticks: a tick that runs
  late (slow repaint) no longer stretches the discussion, and the time the reader
  sleeps is not counted.

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.
- Each second only the clock is repainted, not the whole screen (less work
  for the reader's single core).

## [1.1.10] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.1.9] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.1.8] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.
- The README screenshot shows the game in English.

## [1.1.7] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.1.6] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.1.5] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.1.4] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.1.3] - 2026-11-09

### Fixed
- A language tried once in the game's Language menu no longer sticks for
  good: the game follows KOReader's language (French when KOReader is in
  French), and a language picked in the game holds until KOReader's language
  changes. A language picked with an earlier version is forgotten once.

## [1.1.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.1.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.1.0] - 2026-11-03

### Changed
- No repeats across sessions: a word pair or a place is not dealt again —
  even after closing the game or starting a new one — until every one of the
  selected packs has been played; then only those packs start over. The
  pairs and places already played in the saved game are carried over.

## [1.0.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: Undercover for 3–12 players on one reader passed round the table, with a hand-over screen between players and tap-to-show / tap-to-hide secrets.
- Undercover mode (civilians, 1–3 undercovers, optional Mr. White who may guess the civilians' word when eliminated, with a case-, accent- and typo-tolerant comparison) and Spy mode (one spy, a shared place with roles, the spy may name the place).
- Player names remembered, scores across rounds, optional discussion timer, saved game in progress.
- 1460 French / 1293 English word pairs and 365 French / 362 English spy places with roles, in six themed packs selectable in the menu (History & legends, Geography & monuments, Pop culture, Food, Kids, Mix & laughs).
- Interface in English, French, Spanish and German; content in French or English.
