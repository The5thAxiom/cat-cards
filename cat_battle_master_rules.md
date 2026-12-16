# CAT CLASH — Master Rules

**Version:** Prototype v0.3
**Status:** Working rules draft. Balance values and several timing details should be playtested.

> A fast, tongue-in-cheek cat combat game about powerful orange cats, mysterious black cats, helpless kittens, questionable human decisions, and extremely dramatic rescues.

**How this document relates to the cards**

This document describes the **general structure** of the game: how a turn works, how a clash is resolved, and what kinds of effects cards are allowed to have. It does not list cards. **The "Cat Clash" Google Sheet is the source of truth for every card** (cats, players, Items, Actions, Reactions) and is the implementation of these rules. Card names appear below only as short *examples*. If a card's printed text and this document disagree, the card wins.

**⚠ OPEN** marks a rule that is not settled and needs a decision or a playtest.

---

## Contents

1. [Game overview](#1-game-overview)
2. [Components](#2-components)
3. [Card types at a glance](#3-card-types-at-a-glance)
4. [Core terminology](#4-core-terminology)
5. [Dice and combat formula](#5-dice-and-combat-formula)
6. [Traits](#6-traits)
7. [Clash Powers and Ultimate Clashes](#7-clash-powers-and-ultimate-clashes)
8. [Support cards: Items, Actions and Reactions](#8-support-cards-items-actions-and-reactions)
9. [Setup](#9-setup)
10. [Turn structure](#10-turn-structure)
11. [Resolving a clash](#11-resolving-a-clash)
12. [Hand and deck management](#12-hand-and-deck-management)
13. [Life tokens and winning](#13-life-tokens-and-winning)
14. [Worked example](#14-worked-example)
15. [Optional mode: Cat Showdown (Top Trumps)](#15-optional-mode-cat-showdown-top-trumps)
16. [Card-design guidelines](#16-card-design-guidelines)
17. [Rules to test and decisions still open](#17-rules-to-test-and-decisions-still-open)

---

## 1. Game overview

Cat Clash is a two-player game. Each player chooses two cats before the game:

- **Attacker:** the cat that attacks during that player's turn.
- **Defender:** the cat that defends during the opponent's turn.

Each player also has a Player card, five Life tokens, and a hand of cards drawn from one shared deck of **Items, Actions and Reactions** (called Support cards).

The aim is to win clashes and remove the opponent's Life tokens. The first player to lose all five Life tokens loses the game.

Design principles:

- Simple arithmetic: roll dice and add bonuses. **No subtraction modifiers.**
- Cats have distinct personalities and specializations.
- **D20-versus-D12 differences are intentional.** A cat built for strong offense is given a deliberately weaker defense, and the reverse. No special mechanic cancels maximum rolls.
- Traits create interactions. Most are non-numerical, but a Trait may give a small flat **+1**.
- Clash Powers provide bonus dice or special effects.
- Items provide small, fixed, consumable bonuses.
- Actions create proactive effects before a clash.
- Reactions create interruptions, rescues and reversals when their triggers occur.
- The rules should stay quick, funny and easy to remember. Strategy should help, but dice luck should always matter.

---

## 2. Components

### Per player

- 1 Player card
- 2 Cat cards: one Attacker and one Defender
- 5 Life tokens
- A hand of cards from the shared deck
- A **board**: the area in front of the player holding their two cats and any Items or Actions placed on them

### Shared components

- 1 common draw pile containing Items, Actions and Reactions
- 1 common discard pile
- A D&D dice set: D20, D12, D10, D8, D6 and D4

All three Support card types are shuffled into **one** deck. There are no separate decks.

---

## 3. Card types at a glance

| Card | What it is | When it is used |
|---|---|---|
| **Cat card** | A fighter with an Attack die, a Defense die, one or more Traits, zero or more Clash Powers, and tags | Chosen in setup; fixed as Attacker or Defender |
| **Player card** | The human's personality: a Trait, a Clash Power and an Ultimate Clash | Throughout the game |
| **Item** | Consumable card placed on (equipped to) a cat; small fixed bonus or object effect | Placed on your turn; used when its clash comes |
| **Action** | Proactive card that changes the coming clash | Placed on your turn |
| **Reaction** | Card played in response to a trigger | Any time its trigger occurs |

**Cat card fields:** name, Attack die (D20 or D12), Defense die (D20 or D12), Traits (one or more), Clash Powers (zero or more), tags (for example KITTEN, ORANGE, BLACK, EEPY, MOMMA).

**Player card fields:** Trait, Clash Power, Ultimate Clash. Not every player card needs all three.

Cat roles are fixed for the standard game. Players do not switch their Attacker and Defender during a match.

---

## 4. Core terminology

**Clash:** One attack against an opposing Defender. Both players roll and compare totals.

**Active cat:** The cat currently attacking or defending in a clash.

**Companion / helper:** The other cat on a player's team, when an ability lets it help the active cat (for example, borrowing its Defense die).

**Board:** A player's area: their two cats, the Items equipped on them, and any Action placed for the coming clash.

**Place:** To put an Item or Action down on your board during your turn or in setup.

**Equipped:** An Item placed on a cat. A cat is "equipped" while at least one Item is on it.

**Trait:** An automatic ability printed on a card. It applies while its card is directly taking part and its condition is met.

**Clash Power:** An optional ability a player selects for a clash. Usually grants a bonus die, but may be a special effect.

**Ultimate Clash:** A player's big, once-per-game Clash Power.

**Bonus die:** The extra die (D4, D6, D8, D10) granted by a Clash Power or Ultimate Clash.

**Flat bonus:** A fixed number added to a total (from an Item, Action, Reaction, Trait, or a counting effect).

**Damage type:** Every clash is **Normal** or **Sound** (section 5.5).

**Common deck:** The shared pile of Support cards.

---

## 5. Dice and combat formula

### 5.1 Base dice

Each cat has an Attack die and a Defense die, each either a D20 or a D12.

- D20 is a strong or specialized stat; D12 is a weaker one.
- Cats are normally specialists (for example D20 attack with D12 defense). The stat split is a core part of a cat's identity.
- There is no critical-hit or maximum-roll rule. A natural 20 or 12 is just the result rolled.

⚠ OPEN: A cat with D20 in both stats breaks the principle that strength in one area is paid for in the other. Decide whether such cats are allowed, and if so what keeps them in check (rarity, a weaker Trait or no Clash Powers).

### 5.2 Bonus dice

Only **one Clash Power may be used per side per clash**. A side picks either an eligible Cat Clash Power or one of its Player powers (the Clash Power or the Ultimate Clash).

| Die | Typical source | Intended role |
|---|---|---|
| D4 | Player Clash Power | Small, repeatable player contribution |
| D6 | Cat Clash Power | Normal cat signature ability |
| D8 | Cat Clash Power | Stronger, more conditional cat ability |
| D10 | Player Ultimate Clash | Powerful once-per-game player intervention |

A D8 replaces a D6; it is not rolled in addition. A D10 replaces any other bonus die. A Clash Power may instead be a non-dice effect (for example stealing an Item); it still uses the single Clash Power slot.

⚠ OPEN: the one-Clash-Power-per-side limit is carried over from the earlier draft. A cat can hold two Clash Powers with the same die (for example two D6 attack powers, one of them conditional). Decide whether any powers may stack, because under the limit the narrower power would add nothing.

### 5.3 Combat formula

**Combat total = Base die + one selected bonus die (if any) + all applicable flat bonuses**

Flat bonuses may come from Items, Actions, Reactions, Traits, and from effects that count things on the board.

Example: `D20 base + D6 bonus die + 1 (Item) + 1 (Action)`

### 5.4 No subtraction

The game does not use negative numerical modifiers. Debuffs use effects such as:

- Interrupting or cancelling an ability or card.
- Stealing an Item.
- Removing an Item from the board.
- Ignoring the effects of opposing cats.
- Removing dice of a certain type (for example Sound dice).
- Replacing one die or ability with another.

A reroll effect is a possible design tool (a die can be forced to reroll at most once per clash, and the new result is used), but nothing requires it right now.

### 5.5 Damage types

Every clash is **Normal** unless an ability labels it **Sound**.

- Cats and players can have Sound abilities that add a bonus die or flat bonus to a Sound attack.
- Some cats are **immune** to Sound: the attacker must remove all dice that do Sound damage.
- Other cards can boost Sound attacks.

Example: a screaming attacker adds a Sound bonus die; a cat that "can't hear you" makes the attacker remove that die.

⚠ OPEN: does Sound immunity remove only dice, or also Sound flat bonuses?

---

## 6. Traits

Traits are automatic abilities. A Trait may:

- Change who holds an Item (steal, swap, place, protect).
- Change how many Items a cat can carry.
- Let a cat borrow a companion's stat.
- Grant immunity or change how a damage type works.
- Give a small **flat +1** when a condition is met.

A Trait's numerical bonus is always **+1**. This keeps Traits a small edge so they do not outshine Items, Actions or Reactions. Larger numbers belong on Support cards.

### 6.1 When Traits apply

- The active cat's Traits apply when that cat directly attacks or defends and the condition is met.
- Some Traits name a wider scope in their text (any cat on your side, or the cat and its companion). Follow the card text.
- A helper's own Traits do **not** apply just because it is helping, unless the card says so. ⚠ OPEN
- Player Traits apply to the player for the game, as stated (for example in setup, on your turn, or on defense).
- A Trait does not use the Clash Power slot.

### 6.2 Companion-based Traits

- **Borrowing:** a Trait can let a cat use its companion's stat. Example: a Kitten uses its companion's Defense die instead of its own.
- **Special Bonds:** a Trait can work only when a named cat is the companion. Example: if Isabella is the companion, Mango may freely swap their Items in setup.

Companion help can be interrupted by Reactions (section 8.4).

### 6.3 Design notes

Avoid broad wording such as "ignore all Actions" unless it is meant to be an exceptionally strong ability.

---

## 7. Clash Powers and Ultimate Clashes

Clash Powers are optional. The player chooses whether to use one, based on the clash and the power's condition.

### 7.1 Cat Clash Powers

- Usually a D6; a more conditional power may be a D8.
- A cat may have several, each with its own condition and side (attack or defense).
- Conditions usually depend on the opponent's tag, an Item equipped, or a companion's state.

Examples: a bite power that adds a D6 on any attack; a defensive power that adds a D6 only if the cat has a Food Token equipped; a stronger D8 version that needs both cats to hold Food Tokens.

### 7.2 Player Clash Powers

- A repeatable power, normally a D4 or a special effect.
- A player power may be an effect instead of a die. Example: steal an opponent's Item before the clash and return it afterwards.

### 7.3 Ultimate Clashes

- A player's dramatic power, normally a D10 or a large effect.
- **Once per game.** (Carried over from the earlier draft. ⚠ OPEN: confirm.)
- Because it uses the one slot, it replaces any other Clash Power for that clash.
- An Ultimate may add a flat bonus on top of its die, such as a count of Kittens or Food Tokens on the board.
- An Ultimate may instead ignore the effects of opposing cats for that turn. ⚠ OPEN: define whether "effects" means Traits, Clash Powers or both.

### 7.4 Using a Clash Power

- Declare the chosen Clash Power **before** rolling the base dice, so a player cannot pick one after seeing a bad roll.
- The condition must be met when it is declared.

---

## 8. Support cards: Items, Actions and Reactions

All three types come from the same common deck. Cards should work across the whole roster. A card normally has a general effect, and may have a second line with an enhanced effect for a tag (such as KITTEN, ORANGE or EEPY).

### 8.1 Items

Items are consumable and placed on a cat on your board.

- **Equipping:** An Item is placed on one of your cats. Unless a Trait says otherwise, a cat holds **one** Item. Example: a Trait that lets a cat hold two.
- **Using:** An Item applies to the clash it is designed for (attack, defense, or the player's choice, as the card says). After its effect resolves, it is discarded.
- **Interactions:** Items can be stolen, swapped in setup, or removed from the board, and many Traits or Clash Powers check whether a cat is equipped.
- **Food Token:** a kind of Item. Several cards refer to Food Tokens on the board.
- **Stacking:** ⚠ OPEN. With cats that can carry more than one Item, and powers that need Items on both cats, the earlier rule "only one Item bonus per clash" no longer works. Decide whether all Items on the active cat apply, and whether the companion's Items apply.

Item values: **+1 general, +2 when a tag matches** (for example a Cardboard Box gives +2 to a Kitten).

### 8.2 Actions

Actions are placed during your turn and change the coming clash. They do not add extra dice unless the card says so.

- Values: **+1 general, +2 when a tag matches.** Example: Zoomies gives +1 attack, +2 for an Orange cat.
- Disruptive Actions use an effect instead of a larger number. Do not combine a large bonus with a strong disruption.

### 8.3 Reactions

Reactions are played when a printed trigger occurs. They do not use your turn's placement allowance, and they count toward your hand limit.

Possible triggers: an opposing cat gets help from a companion; a defending cat fails (would lose) a clash; an Item or ability is used.

- A Reaction that changes a clash must be played before the clash is finalized.
- Reaction values: large flat bonuses (for example +5, or +7 for a KITTEN) or an interruption effect.
- Reactions are the strongest card type because they act after the dice are rolled, so keep them few.

### 8.4 Interrupting companion help

A Reaction may interrupt a cat that is getting help from its companion. In that case the help does not happen and the cat falls back on its own stats. ⚠ OPEN: confirm that "interrupt" means the borrowed die or help is not used, not that the whole action is cancelled.

### 8.5 Timing labels

Each card shows a clear timing label:

- **SETUP:** may be played during setup if its text allows.
- **PLACE:** an Item or Action placed during your turn.
- **REACTION:** played the moment its trigger occurs.

---

## 9. Setup

1. Each player chooses two Cat cards.
2. Each player assigns one cat as Attacker and one as Defender.
3. Place both Cat cards and the Player card face-up.
4. Give each player five Life tokens.
5. Shuffle all Support cards into one common deck.
6. Each player draws four cards.
7. Each player may place up to **one** Item or Action during setup. Reactions cannot normally be played in setup.
   - A Player Trait or a cat's Special Bond may change this (for example allowing two Actions but no Items, or free swapping of Items between cats).
8. Player A takes the first turn.

Cat roles stay fixed for the game.

---

## 10. Turn structure

There is **no Prepare mode** and no card that is played specifically to prepare for the next defense. Every turn has the same shape:

1. **Draw:** Draw up to two cards, without exceeding the five-card hand limit.
2. **Place (optional):** Place up to **one** Item **or** one Action.
3. **Attack:** Your Attacker clashes with the opponent's Defender.

Reactions can be played at any time their trigger occurs and do not use the placement step. A Trait or Clash Power may offer a different option in place of placing a card (for example removing an Item from the board).

### ⚠ OPEN: defensive Items without Prepare

Many Items only help a **defending** cat, and several Traits need an Item to be equipped while defending. In this draft, an Item placed on your turn stays equipped on its cat until it is used in a clash, so a defensive Item placed this turn is still there when the opponent attacks. That works, but it is effectively "prep for the next defense". The alternative is to play defensive Items as instants when your cat is attacked, like Reactions. Decide which you intend.

### ⚠ OPEN: is the attack optional?

Prepare was the only way to skip an attack. This draft assumes the attack is **mandatory**, so a player cannot sit back and keep placing cards. Confirm.

### Play limits

- One Item **or** one Action placed per turn.
- Reactions are not limited by the placement allowance.

---

## 11. Resolving a clash

1. **Declare the clash:** the active player uses their Attacker against the opponent's Defender.
2. **Pre-clash effects:** resolve effects that must happen first (theft, removal, a Trait that triggers when attacking or defending).
3. **Apply Traits and placed cards:** apply eligible Traits and the Items or Action that apply to this clash.
4. **Choose Clash Powers:** each side picks at most one and declares it before rolling.
5. **Roll base dice:** a D20 or D12 for attack or defense (a borrowed die if a Trait says so).
6. **Roll bonus dice:** roll the bonus die of the chosen Clash Power, removing any dice that are cancelled (for example Sound dice against a Sound-immune cat).
7. **Reaction window:** resolve Reactions as their triggers occur, before the clash is finalized.
8. **Calculate totals:** base die + selected bonus die + all flat bonuses.
9. **Determine the winner:** the higher total wins. **A tie goes to the Defender.**
10. **Apply the consequence:** if the Attacker wins, the defending player loses one Life token.
11. **Return and discard:** return any Items borrowed for the clash, and discard used Items, Actions and Reactions.

The general rule for ordering is that an effect resolves at its stated trigger and before any result it is allowed to change is finalized.

---

## 12. Hand and deck management

These values are carried over from the earlier draft, as the cards do not set them.

| Rule | Value |
|---|---:|
| Initial draw | 4 cards |
| Setup placement | Up to 1 Item or Action |
| Hand limit | 5 cards |
| Draw at start of turn | Up to 2 cards, without exceeding 5 |
| Turn | Draw, place up to 1 Item or Action, then attack |
| Reactions | Played when triggered; count toward the hand limit |

**Hand limit:** a player may never keep more than five cards. If an effect pushes them above five, follow the card text; otherwise discard down to five at the end of that player's turn.

**Empty-hand recovery (playtest rule):** if a player starts their turn with no cards, they draw five instead of up to two. Remove it if it gives too many cards.

**Draw and discard piles:** one common draw pile and one common discard pile. Used one-shot cards go to the discard pile. When the draw pile is empty, shuffle the discard pile into a new draw pile. Hands are hidden from the opponent.

---

## 13. Life tokens and winning

- Each player begins with five Life tokens.
- When an Attacker wins a clash, the defending player loses one Life token.
- If the Defender wins or ties, no Life token is lost.
- The first player to lose all five Life tokens loses the game.

---

## 14. Worked example

This example uses a few real cards only to illustrate timing. Exact numbers and abilities come from the cards.

**Setup:** Player A's Attacker is Mango (D20 attack). Player B's Defender is Chimli the Kitten (D12 defense, but a Kitten, so she borrows her companion's Defense die). B's companion is Isabella (D20 defense). A has a Treat equipped on Mango (+1 to attack). B has a Cardboard Box equipped on Chimli (+2, because Chimli is a Kitten).

1. **Declare:** Mango attacks Chimli. A declares Mango's Clash Power, a D6 bonus die.
2. **Interrupt:** Chimli is about to borrow Isabella's D20. A plays **Spray Bottle**, so the help is interrupted and Chimli must use her own D12.
3. **Roll:** Mango rolls D20 = 9 and D6 = 3, plus Treat +1, for **13**. Chimli rolls D12 = 4, plus Cardboard Box +2, for **6**.
4. **Reaction:** Chimli would fail to defend, so B plays **Momma to the Rescue**: she is a Kitten, so +7, for **13**.
5. **Result:** 13 against 13 is a tie, and **ties go to the Defender.** B loses no Life token.
6. **Cleanup:** the Treat, Box, Spray Bottle and Momma to the Rescue are discarded.

Spray Bottle only answers companion help, so it cannot cancel Momma to the Rescue.

---

## 15. Optional mode: Cat Showdown (Top Trumps)

Cat Showdown is a separate mode using only the Cat cards. It does not use Life tokens, Support cards, Player cards or Clash Powers.

⚠ OPEN: this mode needs four scores per cat (Attack, Defense, Cuteness, Chaos, usually 1 to 10). The cards do not have them yet.

1. Shuffle the Cat cards and deal them out as evenly as possible.
2. Each player keeps their cards face-down in a pile and looks at their top card.
3. The starting player picks one of the four attributes.
4. Everyone reveals their top card. The highest score wins the revealed cards and puts them at the bottom of their pile.
5. The winner picks the attribute for the next comparison.
6. If scores tie, set the tied cards aside. The winner of the next comparison takes them too.
7. The game ends when one player has all the cards, or when the group stops and the player with the most cards wins.

Showdown scores are separate from Battle dice. A cat's Showdown Attack score does not replace its Attack die.

---

## 16. Card-design guidelines

### 16.1 Identity themes (not rules)

- **Orange cats:** powerful attacks, food obsession, chaos.
- **Black cats:** sneaky, mysterious, lucky.
- **Kittens:** weak alone; depend on companions, rescues and Kitten-specific Items.
- **Eepy cats:** reward cosy Items.
- **Momma cats:** rescue and Kitten-targeting abilities.
- **Sound cats:** deal Sound damage; others may be immune.

Do not add automatic bonuses just because a cat has a tag. Express identity through stats, Traits and Clash Powers.

### 16.2 Value ranges

| Category | Standard range |
|---|---|
| Item | +1 general, +2 with a matching tag |
| Action | +1 general, +2 with a matching tag |
| Reaction | Large flat bonus (+5, or +7 for a KITTEN) or an interruption |
| Trait number | +1 |
| Player Clash Power | D4 or a special effect |
| Cat Clash Power | D6, or D8 for a narrower condition |
| Ultimate Clash | D10 or a large effect, once per game |

Flat bonuses stack with the selected bonus die, so test combinations, especially a D8 plus several +1s on a defender.

### 16.3 Card wording template

**Name**
**Type:** Item / Action / Reaction / Trait / Clash Power / Ultimate Clash
**Timing/Trigger:** when it can be used.
**General effect:** what it does normally.
**Special condition:** a separate line with the enhanced effect for a tag.
**Duration:** usually this clash; specify otherwise.

Design Support cards to work with a broad range of cats: a general effect plus a tag-based enhancement, rather than a card only one named cat can use. Every cat's tags should be printed explicitly on the card.

---

## 17. Rules to test and decisions still open

### 17.1 Open rules decisions

1. **Defensive Items without Prepare:** keep placed Items equipped until used (as drafted), or play defensive Items as instants.
2. **Is the attack mandatory** now that Prepare is gone?
3. **Item capacity and stacking:** do all Items on the active cat apply? Do the companion's Items apply?
4. **One Clash Power per side:** does it still hold, or can some powers stack?
5. **Flat +1 Traits:** do they stack with Items and Reactions to make D12 defenders too strong?
6. **"Interrupt" wording:** what exactly is interrupted when companion help is stopped?
7. **Theft timing:** when does a theft happen, where does the stolen card go, and does it happen if the thief loses?
8. **Sound immunity:** does it remove only dice, or Sound flat bonuses too?
9. **Ultimate Clashes:** confirm once per game; define what "ignore effects" covers.
10. **Helper Traits:** confirm that a helping cat's own Traits do not apply.
11. **Balanced cats (D20/D20):** are they allowed, and what limits them?
12. **Explicit tags:** every cat's tags should be printed on its card.
13. **Cat Showdown scores:** add them to the cards before the mode can be played.

### 17.2 Carried over from the earlier draft, not set by cards

- Hand limit 5; draw up to 2 per turn; initial draw 4.
- A tie goes to the Defender; the first to lose five Life tokens loses.
- Empty-hand recovery (draw 5) is a playtest rule.
- A suggested limit of three Reactions in one chain.
- The reroll guardrail (each die rerolled once per clash), if reroll effects are ever added.
- No maximum-roll clash mechanic. No cat switching in the standard game.
