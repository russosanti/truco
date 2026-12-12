# Truco Argentino: rules summary

This is an English summary of [`reglamento-truco.pdf`](../reglamento-truco.pdf) (the *Reglamento de Truco* from juegosdesalon.com). The game follows it for rule decisions and edge cases. Spanish terms are kept because they are the vocabulary of the game, and the in-game calls are spoken and shown in Spanish.

Each section ends with a **In this game** note. It says what the implementation does, and it flags the few places where the game simplifies or deviates from the reglamento. The reasons for those choices are in the [Design decisions](../README.md#design-decisions-and-justifications) section of the README.

- [Objective and scoring](#objective-and-scoring)
- [Deck and card order](#deck-and-card-order)
- [Dealing, mano and pie](#dealing-mano-and-pie)
- [Order of calls](#order-of-calls)
- [Truco (the tricks)](#truco-the-tricks)
- [Envido](#envido)
- [Flor](#flor)
- [Irse al mazo](#irse-al-mazo)
- [Glossary](#glossary)
- [Parts of the reglamento the game does not cover](#parts-of-the-reglamento-the-game-does-not-cover)

## Objective and scoring

A **chico** is played to **30 tantos** (points). The first 15 are the **malas** and the second 15 are the **buenas**. A **partida** is won by the first side to win **two chicos**. If the first two are split, the third decides it.

**In this game:** `Play Match` is a partida (best of 3 chicos), `Quick Chico` is a single chico, and the scores reset to 0 at the start of each chico (`src/rules/match_rules.lua`). If a chico ends in the middle of a hand, for example because an envido takes someone past 30, the hand stops immediately.

## Deck and card order

Truco uses the 40-card Spanish deck (1–7 and 10–12 in *bastos*, *copas*, *espadas* and *oros*). Card order matters for winning tricks, from strongest to weakest:

| Rank | Card(s) | Name |
|---:|---|---|
| 1 | 1 of espadas | *macho* / *espadilla* |
| 2 | 1 of bastos | *hembra* / *basto* |
| 3 | 7 of espadas | |
| 4 | 7 of oros | |
| 5 | all 3s | |
| 6 | all 2s | |
| 7 | 1 of copas and 1 of oros | *falsos* (false aces) |
| 8 | 12 (*rey*) | *negras* |
| 9 | 11 (*caballo*) | *negras* |
| 10 | 10 (*sota*) | *negras* |
| 11 | 7 of copas and 7 of bastos | *falsos* (false sevens) |
| 12 | 6 | |
| 13 | 5 | |
| 14 | 4 | |

The first four are the **cartas bravas**. Suit does not matter for the other ranks. The table is `CARD_TRICK_TIERS` in `src/card_defs.lua`, where a lower number beats a higher one.

**Point values** (used only for envido and flor): the 10, 11 and 12 (*negras*) count **0**, and every other card counts its face number.

## Dealing, mano and pie

Each player gets 3 cards. The **mano** is the player to the right of the dealer. The mano plays first in the first trick and wins ties in envido and flor. The other player is the **pie**. The dealer changes every hand.

**In this game:** the first dealer is a coin flip, the dealer alternates every hand, and the mano is whoever did not deal (`DealState`, `HandScoreState`).

## Order of calls

Calls happen inside play and are not a separate round. The order of priority is **flor → envido → truco**:

- Flor must be declared before anything else, during the first trick.
- Envido can only be called during the first trick, before the caller's own card is played, and it cannot be called once the truco has been accepted.
- If a player says *truco* first, the opponent can still answer with *envido* before replying to the truco (*"el envido está primero"*). The envido is settled first, and then the truco is answered.
- Reserved words (*quiero*, *no quiero*, *flor*, ...) bind the player who says them.

**In this game:** this flow is in `TrickState`. The `canCallEnvido` and `canInterruptEnvido` methods gate when envido is allowed. Answering a truco with an envido call discards the pending truco. The envido is played out first, and the truco can be called again afterwards.

## Truco (the tricks)

A hand has up to **three tricks** (*bazas*). Whoever wins **two** wins the hand.

- The **mano** leads the first trick. The winner of a trick leads the next one.
- The higher card wins the trick. Equal cards are a **parda** (a tied trick).
- If the **first trick is a parda**, the winner of the second trick wins the hand.
- If the first trick is won and the **second is a parda**, the first trick's winner wins the hand. The third trick is not played.
- If **all three tricks are pardas**, the **mano** wins.
- After a parda, the mano leads the next trick.
- A hand that is never raised is worth **1 tanto**.

### Truco, retruco, vale cuatro

| Call | Value | Who can say it | If answered *no quiero* |
|---|---:|---|---|
| **Truco** | 2 | Anyone, any time | The caller gets 1 |
| **Retruco** | 3 | Only the side that said *quiero* to the truco | The caller gets 2 |
| **Vale cuatro** | 4 | Only the side that said *quiero* to the retruco | The caller gets 3 |

Each call must be accepted with an explicit *quiero* before it can be raised, and *vale cuatro* is the ceiling. Raising is also an answer: "*quiero* y retruco".

**In this game:** `src/rules/truco_rules.lua` implements the values, the rejection payouts (`trucoRejectValue`: the previous level) and who may raise (`availableTrucoCall`). The hand's trick logic is in `src/rules/trick_rules.lua` (`resolveTrick`, `nextLeader`, `isHandDecided`).

## Envido

Envido is a bet on who has the higher *tanto* in the three cards dealt.

**Value of a hand**

- With **two or more cards of the same suit**: the two highest envido values of that suit **+ 20**. The highest possible envido is **33** (a 7 and a 6 of one suit).
- With **three different suits**: the value of the highest single card (so at most 7).
- Figures count 0, so three figures of different suits are worth 0, and two figures of the same suit are worth 20.

**Calls**

| Call | Value |
|---|---|
| **Envido** | 2 |
| **Real envido** | 3 |
| **Falta envido** | The points the leading side still needs to reach 30 |

After a call the opponent can say **quiero**, **no quiero**, or raise with *envido*, *real envido* or *falta envido*. Raising accepts what came before and adds the new stake. Quiero and no quiero close the envido.

**Payouts**

- **Quiero:** both players state their envido, and the higher one wins everything bet. The mano wins ties. A player with a lower value says *"son buenas"* (concedes) instead of announcing a number, and a player with a higher one says *"son mejores"*.
- **No quiero:** the caller wins the amount accepted *before* the last raise, or **1** if the rejected call was the first one. So rejecting a lone envido gives the caller 1, rejecting a real envido or falta envido that opened gives 1, and if a real envido is answered with falta envido and the opener says no quiero, the falta envido caller gets 3 (the real envido that was in the pot).

**In this game:**

- The values and payouts are in `src/rules/envido_rules.lua` and `src/rules/envido_canto.lua`, and the legal raises come from the generic `Canto` engine (`src/objects/canto.lua`).
- Plain *envido* can be said at most twice before only *real envido* and *falta envido* remain, and after *real envido* only *falta envido* is left. This is a common house limit, and the reglamento does not forbid longer chains.
- **Falta envido** pays the points the **leader** needs to reach 30. While both sides are still in the *malas* (the leader has fewer than 15), the winner is paid what **they** need to reach 30 from their own score. This is one of the common variants (the reglamento itself notes that falta envido has several interpretations).
- Envido values are always declared truthfully and automatically. There is no way to misstate a value.
- Envido is not available in a hand where someone has flor.

## Flor

**Flor** is three cards of the same suit. Its value is the three envido values **+ 20** (a 5, 6 and 7 gives 38, the maximum, and three figures gives 20).

- Holding a flor makes declaring it **mandatory**, and it is declared before any other call. Once someone has flor, no envido is played in that hand, and the truco waits until the flor is settled.
- If **only one player** has flor, they score **3** tantos.
- If **both** have flor, they can bet on whose is higher. The answers to *flor* are:
  - **Con flor me achico:** concedes, and the other player scores the stake so far.
  - **Con flor quiero:** accepts and closes the bet.
  - **Contraflor:** raises the stake to **6**.
  - **Contraflor al resto:** raises to the points needed for the leader to reach 30, plus 3 for each flor. After a *contraflor al resto* the only answers are *quiero* and *no quiero*.
- On *quiero* the higher flor wins, and the mano wins ties.

**In this game:**

- Declaring and scoring are in `src/rules/flor_rules.lua` and `src/rules/flor_canto.lua`, and the flow reuses the same `Canto` engine as envido with a different config (`FLOR_CANTO`).
- The stakes are fixed: **flor = 3**, **contraflor = 6**, and **al resto = falta + 2 × 3**. A *me achico* pays 3 or, after a contraflor, 6.
- The flor hand-checking rules (*pedir flor*, penalties for hiding or faking a flor) are not needed, because the game declares flor automatically.

## Irse al mazo

A player can give up the hand by going **al mazo** (folding). The opponent wins the hand and scores the truco value accepted so far, or **1** if the truco was never called.

**In this game:** the `Fold` button does exactly this (`trucoFoldValue`), and the AI can also fold when its read of the hand is poor and a truco stake is already accepted.

## Glossary

| Term | Meaning |
|---|---|
| **Achicar(se)** | To concede a bet (*me achico*) |
| **Bravas** | The four best cards: 1 of espadas, 1 of bastos, 7 of espadas, 7 of oros |
| **Buenas / malas** | The second / first 15 tantos of a chico |
| **Chico** | One game to 30 tantos |
| **Falsos** | The 1s of copas/oros and the 7s of copas/bastos: not bravas |
| **Irse al mazo** | Folding the hand |
| **Mano** | The player who leads and wins ties |
| **Negras** | Figures: 10, 11 and 12 (worth 0 for envido) |
| **Parda** | A tied trick |
| **Partida** | A full match: best of 3 chicos |
| **Pie** | The player who is not the mano |
| **Son buenas / son mejores** | "Your number is good" / "mine is better" |

## Parts of the reglamento the game does not cover

The game is 1 v 1, so the reglamento material that depends on more players or on the physical table is left out:

- Variants with 3, 4, 6 or 8 players (teams, the *gallo*, *pica-pica*, and their different falta envido and contraflor values).
- Hand signals (*señas*) between partners.
- *Pedir flor* (challenging a player who may have hidden a flor) and the penalties for misstating a value or using a wrong word. Values are announced automatically and the game does not allow an incorrect call.
- Rulings on informal expressions (*"envido mi flor"*, *"no hay flor sin truco"*, ...), which only matter when the calls are spoken.
- Scoring with *porotos* (beans or tokens): the game keeps the score itself.
