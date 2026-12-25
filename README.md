# Truco Argentino

**Truco Argentino** is a two-player card game written in Lua with LÖVE 11.5. It was built as my final project for CS50's Introduction to Game Development. You play the Argentine card game *truco* against a computer opponent that bets, bluffs, folds and talks (it has a voice). Matches are played as a best-of-3 *partida*, as a single *chico*, or as a 16-player knockout tournament.

Truco is a game of **hidden information and negotiation**. Nobody wins by being faster or by having better reflexes. You win by reading the other player, deciding when to bet, when to accept, when to raise and when to give up a hand. Most of the code in this project exists to make that conversation between the player and the computer work according to the real rules.

This README explains [why the project is distinct and complex](#why-this-project-is-distinct-and-complex), [how it meets the specification](#how-it-meets-the-specification), [how it was built](#how-it-was-built), [what each file does](#what-is-in-each-file) and [why I made the debatable design decisions](#design-decisions-and-justifications).

- Full rules summary: [`docs/REGLAMENTO.md`](docs/REGLAMENTO.md)
- Original rules document the game is based on: [`reglamento-truco.pdf`](reglamento-truco.pdf)

## Contents

- [Why this project is distinct and complex](#why-this-project-is-distinct-and-complex)
- [How it meets the specification](#how-it-meets-the-specification)
- [Running the game](#running-the-game)
- [How to play](#how-to-play)
- [How it was built](#how-it-was-built)
- [What is in each file](#what-is-in-each-file)
- [Design decisions and justifications](#design-decisions-and-justifications)
- [Credits](#credits)
- [License](#license)

## Why this project is distinct and complex

### Distinctiveness

None of the course projects is a card game, and none is built around negotiation. The assignments are real-time games (Breakout, Flappy Bird, Match-3, Super Mario Bros, Legend of Zelda, Angry Birds, Pokémon) where the player's skill is movement, timing or spatial matching, and where the computer is either absent or a scripted enemy. This game has no movement, physics or tilemap. The core of the experience is a **turn-based conversation under hidden information**: you know your three cards but not your opponent's, and a bet says nothing certain about the cards behind it.

That has some consequences that make the project different from the course games:

- **The opponent is a decision-maker.** The AI does not follow a path or react to collisions. It evaluates its hand, decides whether to bet, accept, raise or decline, and *bluffs* a configurable fraction of the time. A player cannot get through a hand by memorizing a pattern.
- **The game is a rule system taken from the real world.** Truco has a published regulation with exceptions, priorities and edge cases. A large part of the work was reading that regulation and turning it into code that behaves correctly in every case, such as a chico ending halfway through a hand because of an envido, or a truco call being interrupted by an envido call.
- **It has a spoken interface.** The calls are voiced, and some are assembled from parts (for example a number followed by "son mejores"), so the game "talks" like a table of Argentine players.
- **It has a tournament mode** with a generated bracket, simulated results for the matches the player is not in, and different match formats per round.

### Complexity

The project is about 2,800 lines of Lua in `main.lua` and `src/` (not counting third-party libraries in `lib/`), over 43 files. Only a small part of that, roughly 400 lines of state/GUI/utility infrastructure, is adapted from the course distribution (see [Credits](#credits)). The rest is written for this game. The main sources of complexity are the following.

**A pure rules engine.** All the rules live in `src/rules/`, as plain functions with no LÖVE calls and no knowledge of the current game state: how a trick is won, how a hand is decided when there are pardas (`isHandDecided`), how an envido is valued and paid (including the *falta envido* formula and the different payouts for *no quiero*), how a flor is valued and paid, how a truco is raised and rejected, and who wins a chico or a partida. The rest of the game asks these functions questions. That also makes the rule logic easy to read next to the reglamento, one rule at a time.

**One negotiation engine for two kinds of bet.** Envido and flor are both "call, answer, raise" negotiations that end with a *quiero* or *no quiero*, but they escalate differently: envido stakes *add up* and have a ceiling (falta envido), while flor stakes are *fixed* (3, 6, then al resto). I wrote a generic `Canto` class (`src/objects/canto.lua`) that tracks the calls made, who is the caller and who must answer, and the cumulative value. It takes a small config table (`ENVIDO_CANTO` or `FLOR_CANTO`) that defines the call values, which call is the ceiling, and which raises are legal after each call. Both the player's buttons and the AI's choices ask the `Canto` for the legal raises, so illegal calls cannot be made by either side.

**Interleaved negotiations in a single hand.** `TrickState` (about 700 lines) is where truco, envido and flor happen together, and where most of the difficulty is. It handles:

- Flor being **mandatory** and settled before anything else, and cancelling envido for that hand.
- *"El envido está primero"*: answering a truco call with an envido call, which discards the pending truco, resolves the envido first and lets the truco be called again.
- The **showdown order**: the mano declares first, then the pie answers with a number, *son buenas* or *son mejores*, and the points are paid after the announcements.
- A truco raise being at the same time an acceptance (*"quiero y retruco"*), with only the side that accepted allowed to raise next.
- **A chico ending in the middle of a hand.** A bet can push a player past 30 before the hand is over. `HandLoopState:awardPoints` ends the chico immediately and sets a `handAborted` flag so that timers already queued by the interrupted hand (a message box, an AI delay) cannot move the game into a stale state afterwards.
- Animations, message boxes and AI "thinking" delays running on timers that all have to be coordinated with input and with the rules state above.

**A layered state architecture.** The screens (menu, tournament bracket, match, fades, match end) are on a `StateStack`. Inside a match, `HandLoopState` owns a `StateMachine` with `Deal → Trick → Score → Chico` states and the score that persists across hands and chicos. The stack handles which screen is visible and receives input, and the machine handles the flow of play. The tournament screen starts matches with a callback (`onMatchEnd`), so the same match code is used for a single chico, a partida and every round of a tournament.

**An AI split into four decision modules.** `AiStub` chooses which card to play (win as cheaply as possible, lead strong only once the hand is decisive), `EnvidoAiStub` and `FlorAiStub` rate the hand into tiers and choose among the legal calls, and `TrucoAiStub` reads the position (strong, uncertain, weak) from the cards and the tricks won so far and decides whether to call, accept, raise or fold. A shared `AiConfig` provides an `aggression` setting that moves the tier thresholds and a `bluffRate` that randomly moves a tier up or down, so the opponent sometimes bets on nothing and sometimes passes on a good hand. The AI gets a small delay before acting so that it feels like another person.

**A tournament mode.** `tournament_bracket.lua` seeds the player in a random slot of a 16-slot bracket against 15 generated opponents with unique names (`opponent_names.lua`), resolves the matches the player is not playing, and advances rounds. The bracket is drawn as a tree. The early rounds are a single chico, and the final is a best of three.

**Audio built from parts.** `src/utils/audio.lua` crossfades two music tracks between menu and match, plays a pitch-varied card sound, and chains voice clips so that numbers and phrases are spoken one after another (`Audio.say`). The clips are generated by two scripts in `tools/` (`gen_voices.py` with macOS text-to-speech and `gen_sfx.py` by synthesizing noise), with a separate voice for each player and one clip for every envido/flor value from 0 to 38.

## How it meets the specification

- **Lua and LÖVE.** The game is written in Lua and built with LÖVE 11.5.
- **A complete experience.** It boots to a title menu, you choose a format, you play the match, and a result screen takes you back to the title (or back to the bracket in a tournament).
- **Game states.** The screens are `MenuState`, `TournamentState`, `HandLoopState`, `MatchEndState` and the two fade states. Inside a match there are four more: `DealState`, `TrickState`, `HandScoreState` and `ChicoScoreState`.
- **Winning and losing.** The first side to 30 points wins a chico, and two chicos win a partida. You can lose to the computer. In a tournament, one lost match knocks you out, and four wins make you champion.
- **Quitting.** Press Esc at any time or close the window.
- **Original work.** The rules, negotiation, AI, tournament and audio code were written for this game. Reused course code and third-party material are listed in [Credits](#credits).

## Running the game

Requires [LÖVE 11.5](https://love2d.org/). From the project folder:

```bash
love .
```

The main menu has three options:

- **Play Match**: a best-of-3 *partida*. The first to win two chicos wins.
- **Quick Chico**: a single chico to 30 points.
- **Tournament**: a 16-player single-elimination bracket against named AI opponents.

**Controls**

| Action | Keyboard | Mouse |
|---|---|---|
| Navigate menus / continue | Arrow keys, Enter | Click (the match result screen needs Enter) |
| Choose a card | Left / Right, then Enter | Hover to lift a card, click to play it |
| Make a call (Envido, Truco, Quiero, ...) | The number shown on the button (`1`, `2`, ...) | Click the button on the right |
| Quit | Esc | Close the window |

The window is resizable. The game is drawn on a 384×216 virtual screen and scaled up.

## How to play

This is a summary. The full version, with a note on how each rule is implemented, is in [`docs/REGLAMENTO.md`](docs/REGLAMENTO.md).

**The goal.** A chico is played to 30 points. A partida is the best of three chicos. Each hand, both players get three cards from the 40-card Spanish deck.

**The tricks (truco).** A hand is up to three tricks. Each player plays one card per trick, the higher card wins, and whoever wins two tricks wins the hand. The ranking is not the natural order of the numbers: the ace of spades, ace of clubs (*bastos*), seven of spades and seven of gold coins (*oros*) are the four strongest cards, followed by the 3s, 2s, and so on. A tie is a *parda*, and there are rules for how pardas decide a hand. A hand is worth 1 point unless someone bets on it.

**The bets.** Before and during play, either player can raise the stakes with spoken calls, and the opponent must answer *quiero* (accept), *no quiero* (decline and give up the points at stake) or raise again:

- **Truco → Retruco → Vale cuatro** raises the hand's value to 2, 3 and 4 points.
- **Envido, Real envido, Falta envido** are a side bet, only in the first trick, on who holds the higher "envido" (two cards of one suit count 20 plus their values). They can be raised on top of each other.
- **Flor** is three cards of the same suit. It must be declared, it is worth 3 points, and it can be contested with **Contraflor** and **Contraflor al resto**.
- **Fold** (*irse al mazo*) gives the hand to the opponent.

The calls are made with buttons and are spoken aloud by the voices of both players. The opponent can raise, accept, decline or bluff at any point.

## How it was built

I built the game in layers, each one playable before the next was added.

I started with the cards: the 40-card deck, the unusual trick ranking (kept as a lookup table in `card_defs.lua`, because it cannot be derived from the numbers) and the three-trick hand with its parda rules. Envido came next, followed by truco, retruco and vale cuatro, and then an AI that could answer those calls.

With a match working, I added the title menu and the tournament. Flor came after that, and it is why envido's call-and-answer logic is a generic `Canto` engine with one config per bet instead of two copies of similar code. The last steps were the screen fades, a code cleanup, and the music and voices.

Most of the hard problems came from things happening in the middle of other things. An envido can answer a truco that is still waiting for a reply, so `TrickState` has to discard the pending truco, settle the envido and let the truco be called again. A bet can also end a chico while timers from the unfinished hand are still queued, which is what the `handAborted` flag guards against.

## What is in each file

```text
main.lua                    LÖVE entry point: window and virtual screen setup, global input, update/draw loop
reglamento-truco.pdf        The rules document the game follows
docs/REGLAMENTO.md          English summary of the rules, with notes on the implementation

src/
├── Dependencies.lua        Loads libraries, assets (card sprites, fonts) and every module in order
├── StateMachine.lua        Small state machine used inside a match
├── constants.lua           Window and virtual-screen sizes
├── card_defs.lua           Suits, ranks, trick-strength table and envido value of each card
├── objects/
│   ├── Card.lua            A card: suit, rank, trick strength, envido value, comparison
│   ├── Deck.lua            40-card deck: build, shuffle, deal
│   └── canto.lua           Generic call/answer/raise engine shared by envido and flor
├── rules/                  Pure game rules (no LÖVE, no UI)
│   ├── trick_rules.lua     Trick winner, who leads next, when a hand is decided (pardas)
│   ├── truco_rules.lua     Truco/Retruco/Vale cuatro values, rejection value, fold value, who can raise
│   ├── envido_rules.lua    Envido value of a hand, winner, rejection value, falta envido value
│   ├── envido_canto.lua    Envido config for the Canto engine, and the payout of an envido
│   ├── flor_rules.lua      Detecting a flor, its value, its winner
│   ├── flor_canto.lua      Flor config for the Canto engine, and the payout of a flor
│   └── match_rules.lua     Chico and partida winners
├── ai/
│   ├── ai_config.lua       Aggression and bluff settings and tier-shifting helpers
│   ├── AiStub.lua          Card choice
│   ├── EnvidoAiStub.lua    Envido calls and answers
│   ├── FlorAiStub.lua      Flor answers
│   └── TrucoAiStub.lua     Truco calls, answers and folding
├── states/
│   ├── BaseState.lua       Empty state other states extend
│   ├── StateStack.lua      Stack of screens, rendered bottom to top
│   └── game/
│       ├── MenuState.lua         Title screen with a backdrop of falling cards
│       ├── TournamentState.lua   Bracket display, matchups, elimination and champion screens
│       ├── HandLoopState.lua     A match: scores, dealer, chicos, and the Deal/Trick/Score/Chico machine
│       ├── DealState.lua         Shuffles and deals a hand
│       ├── TrickState.lua        The core of the game: tricks, truco, envido and flor, player input and AI turns
│       ├── HandScoreState.lua    Awards the hand and rotates the dealer
│       ├── ChicoScoreState.lua   Shows the chico result and starts the next chico or ends the match
│       ├── MatchEndState.lua     Result screen that reports back to the menu or the tournament
│       └── FadeInState.lua, FadeOutState.lua   Screen transitions
├── gui/                    Panel and Textbox widgets (Menu and Selection are unused course leftovers)
└── utils/
    ├── Util.lua            Sprite-sheet quad helper and debug printing
    ├── audio.lua           Music crossfades, sound effects and chained voice clips
    ├── opponent_names.lua  Name generation for AI opponents
    ├── sides.lua           `otherSide` helper ('player' <-> 'ai')
    ├── table_render.lua    Drawing helpers: cards, buttons, HUD and score display
    ├── tournament_bracket.lua  Bracket building, advancing and lookup
    └── transition.lua      Fade out, change screen, fade in

tools/                      Offline scripts used to generate the audio (not needed to run the game)
├── gen_voices.py           Generates the voice clips with macOS text-to-speech
└── gen_sfx.py              Synthesizes the card sound effect

graphics/                   Card sprite sheet, card back
fonts/                      Font
sound/                      Music, sound effect and voice clips
lib/                        Third-party libraries (see Credits)
```

## Design decisions and justifications

The rules of truco have many local variants, so a number of decisions had to be made. These are the ones that a reader might question, with the reasoning for each.

**Two players only.** The reglamento allows 2, 3, 4, 6 or 8 players, and 4 (two pairs) is the most common in real life. I implemented the 1-versus-1 version, which is also a standard and fully legitimate way to play. Team play would have required AI partners, signs between partners, a seating order, and other rules about who may call, and none of that adds to the core mechanics (cards, bets and bluffing) that make the game interesting. Spending that effort on making the 1-vs-1 game correct and polished seemed more valuable than a larger but shallower version.

**Flor is included and automatic.** Many tables play without flor because it depends so much on luck, and the reglamento acknowledges this. I included it because it is part of the reglamento and it is the most interesting test of the `Canto` design (it escalates differently from envido). Since the reglamento says a flor *must* be declared, the game declares it for the player automatically, so no one can "forget" to call it. A single flor scores 3 immediately, and two flores are contested with *contraflor* (6) and *contraflor al resto*. The reglamento's penalties for hiding or inventing a flor (*pedir flor*) are not needed because of this.

**Envido values are announced truthfully and automatically.** In a real game a player could announce a wrong number and lose the points. In this game the computer knows both hands, so the number is always correct and the game never lets a player misstate it. The bluffing happens where it matters, in the *betting*: some of the time the AI calls envido with a weak hand or declines a decent one. Giving the AI a lying-about-points mechanic would not have been a real game decision.

**Envido call limits.** The reglamento lets envido be raised "successively". I limited plain *envido* to two calls before only *real envido* and *falta envido* remain, and allowed only *falta envido* after *real envido*. This is how it is commonly played, and it keeps the number of buttons on the screen small and the sequence of legal calls finite.

**Falta envido while both sides are in the *malas*.** The reglamento defines it as what the *leader* needs to reach 30, and also notes there are variants. When nobody has reached 15 yet, this would pay the winner very little if the leader is only slightly ahead, so I use the common variant: the winner is paid what **they** need to reach 30 from their own score. Once someone is in the *buenas* (15 or more), the leader's score is used as in the reglamento.

**Reject values follow the reglamento exactly.** *No quiero* to a truco pays the previous level (Truco 1, Retruco 2, Vale cuatro 3). *No quiero* to an envido pays what was accepted before the last raise, with a minimum of 1. Folding (*irse al mazo*) pays the accepted truco value, or 1 if no truco was called. These are kept as small separate functions (`trucoRejectValue`, `rejectValue`, `trucoFoldValue`) so they can be compared to the reglamento directly.

**A chico can end in the middle of a hand.** If an envido, flor or truco refusal takes a player to 30, the chico ends right away, even though the hand is not finished. This follows the rule that the first to reach 30 wins, and it required the `handAborted` guard described above so that nothing queued by the interrupted hand can still run.

**Scores reset between chicos.** Each chico starts from 0–0, like the sets of a tennis match. The reglamento says the partida is won by the first side to win two chicos, so the score of a chico has no meaning in the next one. The dealer keeps rotating across chicos so that neither player always starts.

**Tournament format.** There are 16 players: the player and 15 generated opponents. The first three rounds (round of 16, quarterfinals and semifinals) are a single chico so that a full run is not too long, and the final is a best of three, to make the last match more important. The matches the player is not in are decided by a coin flip. Simulating those matches with the real AI would add computation and complexity but would never be seen by the player, so it was not worth it. All opponents currently use the same AI settings (`ai_config.lua`) and differ only in their names and in the cards they are dealt.

**A rule-based AI instead of search.** An AI based on search or simulations (for example Monte Carlo) would be more powerful, but harder to understand, to tune and to explain. A rule-based AI split into tiers and positions is readable, can be adjusted with two numbers (`aggression` and `bluffRate`), runs instantly and plays in a way that feels human: it usually bets on good hands, and sometimes does not. It always respects the legal moves given by the `Canto` engine.

**English interface, Spanish calls.** The interface text (menus, hand results) is in English so that anyone reviewing the project can follow it, but all the calls (*Envido*, *Truco*, *Quiero*, *Me achico*, ...) and the voices are in Spanish because they are the vocabulary of the game, and translating them would lose its character. The rules summary in `docs/REGLAMENTO.md` explains every term.

**Low-resolution virtual screen.** The game is drawn at 384×216 and scaled with the `push` library with nearest-neighbour filtering. It keeps the card art crisp at any window size, makes layout in pixel coordinates simple, and matches the approach used in the course.

**Pre-generated voices.** The voice clips are generated once with the macOS `say` command (`tools/gen_voices.py`) and committed, so the game needs nothing extra to run on any platform. Every number from 0 to 38 is a separate clip because envido and flor values are announced during the showdown. A clip is skipped silently if a file is missing, so the game still runs without audio.

**Rules and interface kept apart.** The code in `src/rules/` does not use LÖVE and does not know about screens, so the rules can be read, checked against the reglamento and changed without touching animations or input. `TrickState` is long because it has to connect the rules to timing, input and the AI, but the rules it applies are small, separate functions.

## Credits

**Course code.** The overall structure of the project (the `StateStack`/`BaseState` pattern, `StateMachine`, the GUI widgets in `src/gui/` (of which only `Panel` and `Textbox` are used), `Util.lua` and the structure of `main.lua`/`Dependencies.lua`) is based on the CS50 Games distribution by Colton Ogden, reached through my earlier Pokémon-style project. This is a small part of the code (roughly 400 lines) and is not counted as original work in the complexity argument above. `fonts/font.ttf` is also the font that comes with that distribution.

**Libraries** (in `lib/`):

- [`class.lua`](lib/class.lua), the *hump.class* library by Matthias Richter (MIT).
- [`push.lua`](lib/push.lua), a resolution-handling library by Ulysse Ramage (MIT).
- [`knife`](lib/knife/) (timers, events and other modules), a collection of Lua utilities by airstruck (MIT). The game uses `Timer`.

**Card art.** Spanish playing card artwork based on the deck by Basquetteur, from Wikimedia Commons, licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). The sprite sheets in `graphics/` are derived from it.

**Music.** The menu and match music is licensed through Artlist and is not covered by this repository's MIT license.

**Voices and sound effects.** The voice clips are generated with macOS text-to-speech (`tools/gen_voices.py`). The card sound effect is synthesized by `tools/gen_sfx.py`.

**Rules.** The game follows the *Reglamento de Truco* from [juegosdesalon.com](https://www.juegosdesalon.com), included as [`reglamento-truco.pdf`](reglamento-truco.pdf) and summarized in [`docs/REGLAMENTO.md`](docs/REGLAMENTO.md).

## License

Project code is licensed under the MIT License. See [`LICENSE`](LICENSE) for details. The card artwork (CC BY-SA 3.0) and the music (Artlist) keep their own licenses, as described above.
