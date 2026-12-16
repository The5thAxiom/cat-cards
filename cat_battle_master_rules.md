# CAT BATTLE — Master Rules & Game Design Document

**Version:** Prototype v0.1  
**Status:** Working rules draft — balance values and several timing details should be playtested.

> A fast, tongue-in-cheek cat combat game about powerful orange cats, mysterious black cats, helpless kittens, questionable human decisions, and extremely dramatic rescues.

---

## Contents

1. [Game overview](#1-game-overview)
2. [Components](#2-components)
3. [Cat cards and player cards](#3-cat-cards-and-player-cards)
4. [Core terminology](#4-core-terminology)
5. [Dice and combat formula](#5-dice-and-combat-formula)
6. [Traits](#6-traits)
7. [Clash Powers](#7-clash-powers)
8. [Items, Actions and Reactions](#8-items-actions-and-reactions)
9. [Setup](#9-setup)
10. [Turn structure](#10-turn-structure)
11. [Resolving a clash](#11-resolving-a-clash)
12. [Hand and deck management](#12-hand-and-deck-management)
13. [Life tokens and winning](#13-life-tokens-and-winning)
14. [Worked example](#14-worked-example)
15. [Optional mode: Cat Showdown (Top Trumps)](#15-optional-mode-cat-showdown-top-trumps)
16. [Starter examples and card-design guidance](#16-starter-examples-and-card-design-guidance)
17. [Rules to test and decisions still open](#17-rules-to-test-and-decisions-still-open)

---

## 1. Game overview

Cat Battle is a two-player game. Each player chooses two cats before the game:

- **Attacker:** the cat that attacks during that player's turn.
- **Defender:** the cat that defends during the opponent's turn.

Each player also has a Player card, five Life tokens, and a hand of cards drawn from one shared deck. The shared deck contains **Items, Actions and Reactions**.

The aim is to win clashes and remove the opponent's Life tokens. The first player to lose all five Life tokens loses the game.

The design principles are:

- Simple arithmetic: roll dice and add bonuses. **No subtraction modifiers.**
- Cats have distinct personalities and specializations.
- D20-versus-D12 differences are intentional. A D20 stat is stronger than a D12 stat; no special mechanic is currently used to cancel maximum rolls.
- Traits create interactions; they do not grant numerical combat bonuses.
- Clash Powers provide the ability dice or special effects.
- Items provide small, fixed, consumable bonuses.
- Actions create proactive effects before a clash.
- Reactions create interruptions, rescues and reversals when their triggers occur.
- The rules should stay quick, funny and easy to remember.

---

## 2. Components

### Per player

- 1 Player card
- 2 Cat cards: one Attacker and one Defender
- 5 Life tokens
- A hand of cards from the shared deck

### Shared components

- 1 common draw pile containing Items, Actions and Reactions
- 1 common discard pile
- D&D dice set: D20, D12, D10, D8, D6 and D4

There are **not** separate Item, Action or Reaction decks. All three card categories are shuffled together.

---

## 3. Cat cards and player cards

### 3.1 Cat cards

Each Cat card should show:

- Cat name
- Cat type/tags (for example: Kitten, Adult, Orange, Black)
- Attack die (D20 or D12)
- Defense die (D20 or D12)
- Trait
- Attack Clash Power (optional)
- Defense Clash Power (optional)
- In the optional Cat Showdown mode: Attack, Defense, Cuteness and Chaos scores

A cat can have one Trait and may have an Attack Clash Power, a Defense Clash Power, both, or neither. The two Clash Powers are not used together: the player can select only one Clash Power for a side in a clash.

Cat roles are fixed for the standard game. Players do not switch their Attacker and Defender during a match.

### 3.2 Player cards

Each Player card should show:

- Player name/archetype
- One Trait
- One repeatable/basic Clash Power (normally D4)
- One special Clash Power (normally D10, once per game)

Player cards represent the human's personality and way of helping their cats. Their Traits should interact with items, cat types, other Traits or game events rather than giving direct numerical bonuses.

---

## 4. Core terminology

**Clash:** One attack against an opposing Defender. Both players roll and compare totals.

**Active cat:** The cat currently attacking or defending in a clash.

**Companion/helper:** The other cat on a player's team when an ability allows it to help the active cat.

**Trait:** An automatic, non-numerical ability. It applies when its card is actively taking part in an attack or defense and its conditions are met.

**Clash Power:** An optional ability selected for a clash. It may grant an ability die or perform a special effect, such as borrowing a companion's stat or forcing a reroll.

**Item:** A consumable card that provides a fixed bonus or simple item effect.

**Action:** A proactive card played before a clash to change the conditions of that clash.

**Reaction:** A card played when its stated trigger occurs. A trigger can happen when an Item is played, when an ability is used, after dice are rolled, or when another specified event occurs during a clash.

**Common deck:** The single shared pile containing all Items, Actions and Reactions.

---

## 5. Dice and combat formula

### 5.1 Base dice

Each cat has an Attack die and a Defense die. Each is either a D20 or a D12.

- D20 represents a stronger or more specialized stat.
- D12 represents a weaker stat or a trade-off in an otherwise capable cat.
- The D20/D12 imbalance is intentional.
- There is currently no critical-hit or maximum-roll clash rule. A natural 20 or 12 is simply the result rolled.

Cats can be specialists (for example, D20 attack and D12 defense) or more balanced cats. Their stat distribution is a key part of their identity.

### 5.2 Clash Power dice

Only **one Clash Power may be selected per side per clash**. The player chooses either an eligible Cat Clash Power or one of their Player Clash Powers.

| Die | Source | Intended role |
|---|---|---|
| D4 | Player basic Clash Power | Small, repeatable player contribution |
| D6 | Cat Clash Power | Normal cat signature ability; broader condition |
| D8 | Cat Clash Power | Stronger, more specific/situational cat ability |
| D10 | Player special Clash Power | Powerful, once-per-game player intervention |

D8 replaces D6; it is not rolled in addition to D6. D10 replaces the player's D4 or the cat's available Clash Power for that clash; it is not stacked with another ability die.

A Clash Power can instead be a non-numerical effect (for example, borrowing a companion's base stat or forcing a reroll). It still uses the one Clash Power slot.

### 5.3 Combat formula

The basic formula is:

**Combat total = Base die + one selected Clash Power result (if any) + applicable fixed bonuses**

Fixed bonuses may come from Items, Actions or Reactions. Traits never add numerical bonuses.

Example:

`D20 base roll + D6 cat Clash Power + 2 item bonus`

A side cannot add both its cat's D6/D8 and its player's D4/D10. It chooses only one Clash Power.

### 5.4 No subtraction

The game does not use negative numerical modifiers. Debuffs use effects such as:

- Force an opponent to reroll a die; the new result must be used.
- Disable an ability for the current clash.
- Cancel an Item, Action or Reaction.
- Replace a die or ability with another specified die/ability.

A proposed guardrail is that each die can be rerolled at most once per clash. This should be tested.

---

## 6. Traits

Traits are automatic, non-numerical abilities. They do **not** add +1, +2, +3 or any other number to a combat total.

Traits instead affect how cards and cats interact. They may:

- Interact with an Item (for example, protect a Cardboard Box or react to Catnip).
- Interact with a cat type/tag (for example, KITTEN, ORANGE or BLACK).
- Interact with another Trait.
- Steal, protect, redirect, reveal, draw, cancel or alter the use of an Item or ability, where the card text allows it.
- Trigger when the cat attacks or defends, regardless of whether it wins, if the Trait says so.

### 6.1 When Traits apply

- The active cat's Trait applies when that cat is directly attacking or defending, provided its trigger is met.
- The Player's Trait applies in clashes involving that player when its trigger is met.
- A helper/companion's Trait does **not** apply when that cat is merely helping another cat.
- A Trait may apply automatically without using the Clash Power slot, as long as it does not grant an extra combat die or numerical bonus.

If a Trait is disabled by an Action or Reaction, follow that card's text for the duration of the effect.

### 6.2 Cat Trait example

**Bhukkad — Mango**  
When Mango attacks, steal one Food item from the opponent's active cat if it has one. This happens even if Mango loses the clash.

Bhukkad changes item ownership; it does not add to Mango's combat total.

### 6.3 Player Trait examples

- **Coupon Collector:** When drawing a card, reveal it. If it is an Item, you may keep it or discard it and draw a replacement (subject to the draw/hand limit rules).
- **Overprotective:** Your KITTEN cats cannot have their companion-dependent abilities disabled by a specified class of Action cards.
- **Hoarder:** Your hand limit is increased by one. (This is an example of a rule-changing Trait, not a combat bonus.)
- **Cat Expert:** You may look at the top card of the common deck once per turn.

Traits should be powerful in interesting ways, but avoid broad wording such as "ignore all Actions" unless it is intended to be an exceptionally strong ability.

---

## 7. Clash Powers

Clash Powers are optional. The player chooses whether to use one, based on the current clash and the power's condition.

### 7.1 Cat Clash Powers

- **D6:** A cat's normal signature power. Its condition should be reasonably achievable and not tied to one extremely rare event.
- **D8:** A more specialized power. Its condition should be narrower or require a particular combination of cat type, Item, companion or clash situation.
- A cat may have different Attack and Defense Clash Powers.
- The active cat's eligible Clash Power competes with the Player's Clash Power for the single available slot.

Examples:

**Kaccha Mango Bite — Mango (Attack, D6)**  
When Mango attacks a KITTEN, roll D6 and add it to the attack total.

**Enhanced Kaccha Mango Bite — Mango (Attack, D8)**  
If the stated additional condition is met (for example, Mango's companion is also a KITTEN), use D8 instead of D6. The exact condition should be printed on Mango's card.

**Helping Hand — Chimli (Defense, special effect)**  
When Chimli defends, she may use her companion's Defense die instead of her own. This uses Chimli's Clash Power slot. The companion's Trait does not activate because it is helping rather than directly defending.

### 7.2 Player Clash Powers

Each Player card has:

- A **basic Clash Power**, normally D4, available whenever its condition is met.
- A **special Clash Power**, normally D10, usable once per game.

The player chooses one eligible Clash Power per clash. D10 replaces D4; it does not stack with it. A player may also choose an eligible cat Clash Power instead of either player power.

Examples:

**Pep Talk — Basic (D4)**  
When your active cat has an Item equipped, roll D4 and add it to your combat total.

**Helicopter Parent — Basic (D4)**  
When defending with a KITTEN, roll D4 and add it to your combat total.

**Competitive Spirit — Basic (D4)**  
When attacking a cat whose base die is higher than yours, roll D4 and add it to your combat total.

**Emergency Hype — Special (D10, once per game)**  
When your active cat has an Item equipped, roll D10 and add it to your combat total. This replaces any other Clash Power for that clash.

**Full Zoomies — Special (D10, once per game)**  
When attacking with an ORANGE cat, roll D10 and add it to your combat total.

**Not On My Watch — Special (D10, once per game)**  
When defending, roll D10 and add it to your combat total. It must be declared before dice are rolled, not after seeing that the cat is losing.

### 7.3 Clash Power design guidelines

- D4: broad, repeatable player ability; modest average contribution.
- D6: normal cat signature ability; reasonably common condition.
- D8: specialist cat ability; more specific condition.
- D10: dramatic player ability; once per game.
- Don't allow two Clash Powers to stack.
- Declare the selected Clash Power before rolling the base dice. This prevents players from waiting to see a poor roll before deciding whether to use a power.

---

## 8. Items, Actions and Reactions

All three card types are drawn from the same common deck. Cards should work across the roster rather than being locked to one named cat.

A card can have a general effect and an enhanced/special condition based on a broad cat tag such as KITTEN, ADULT, ORANGE or BLACK. The condition is printed as a separate line on the card.

### 8.1 Items

Items are consumable, simple and predictable. They provide fixed bonuses or straightforward object effects.

Suggested bonus scale:

| Item strength | Suggested bonus |
|---|---:|
| Basic/general Item | +1 |
| Conditional/specialized Item | +2 |
| Exceptionally narrow Item | +3 (use sparingly; not a standard value) |

Examples:

**Food Token**
- General: +1 to either attack or defense for one clash.
- Special condition (example): +2 instead when used by a KITTEN.

**Cardboard Box**
- General: +1 defense.
- Special condition: +2 defense for a KITTEN.

**Protective Blanket**
- General: +1 defense.
- Special condition: +2 defense for a KITTEN.

**Feather Wand**
- General: +1 attack.
- Special condition: +2 attack for a cat with the CURIOUS tag.

**Fancy Feast**
- General: +1 to attack or defense.
- Special condition: +2 when used by an ORANGE cat.

Items are used for one clash and then discarded. Only one Item bonus/effect may be used by a player in a given clash. Items do not stack, including Food Tokens: Food is an Item card, not a stackable token resource. An Item can be assigned to attack or defense as stated by its text, but does not grant both bonuses in the same clash.

### 8.2 Actions

Actions are proactive cards played **before a clash**. They change the conditions of the clash or provide a one-time effect. They do not introduce extra dice unless the card explicitly says so (the normal design preference is fixed effects, not extra dice).

Suggested numerical scale:

| Action strength | Suggested bonus |
|---|---:|
| Broad/basic Action | +2 |
| Conditional Action | +3 |
| Powerful Action | Prefer a disruptive effect instead of a larger number |

Examples:

**Zoomies!**
- General: Your attacking cat gets +2.
- Special condition: An ORANGE cat gets +3 instead.

**Treat Toss**
- General: Your defending cat gets +2.
- Special condition: A KITTEN gets +3 instead.

**Laser Pointer**
- Before the clash, the opposing cat cannot use a companion-dependent Clash Power during this clash.
- A more specific version may also prevent a KITTEN from borrowing its companion's base Defense die. If used, print this as the card's additional special condition.

**Vacuum Cleaner**
- Before the clash, the opposing cat must reroll its base die and use the new result; or, in an alternative version, it cannot use a specified Clash Power. Choose one effect for the printed card rather than combining both.

**Hide and Seek**
- Your defending cat may use its companion's base Defense die without needing its own companion-dependent Clash Power. This should be treated as a strong, specific Action.

Do not combine a large numerical bonus and a powerful disruptive effect on the same Action card.

### 8.3 Reactions

Reactions are event-triggered cards. They are not called Counters. A Reaction can be played whenever its printed condition occurs, including:

- When an opponent places an Item.
- When an opponent uses an ability.
- After dice have been rolled.
- When a defending cat would lose a clash.
- When another Reaction is played, if the Reaction's text allows it.

If a Reaction changes the outcome of a clash, it must be played before that clash is finalized. Once the clash is finalized, only a Reaction that explicitly changes a post-clash consequence can be played.

Suggested numerical scale:

| Reaction strength | Suggested bonus |
|---|---:|
| General reaction | +2 |
| Specific/high-impact condition | +4 to +5 |
| Cancellation or disruption | Usually no numerical bonus |

Examples:

**Momma to the Rescue**  
Trigger: Your defending cat would lose the current clash.
- General effect: +2 to the defending cat's total.
- Special condition: +5 instead if the defending cat is a KITTEN.

**Spray Bottle**  
Trigger: An opponent plays a Reaction that allows another cat/companion to help or rescue their active cat. Cancel that Reaction's effect. This is a Reaction, not an Action.

**Just Say Meow!**  
Trigger: An opponent plays a Reaction. Cancel the most recently played eligible Reaction.

**Not Today!**  
Trigger: An Action or Reaction targets one of your cats. Cancel that card's effect, if it is an eligible target.

**Knocked Off the Table**  
Trigger: An opponent plays an Item. Cancel that Item's effect, if the card's targeting rules allow it.

### 8.4 Timing labels

Every card should show a clear timing label:

- **SETUP:** May be played during setup if its text allows.
- **PRE-CLASH:** Item or Action played before the clash.
- **REACTION:** Played immediately when its trigger occurs.

Items are generally PRE-CLASH. Actions are PRE-CLASH. Reactions are trigger-based and may happen during the item-placement sequence or during a clash.

### 8.5 No-subtraction debuffs

Do not print effects such as "−2 attack" or "−3 defense". Use:

- Reroll a die and use the new result.
- Disable a specified Trait or Clash Power for this clash.
- Cancel a specified Item, Action or Reaction.
- Replace a specified die or ability with another one.

A recommended safeguard is that each individual die can be forced to reroll only once per clash. The new result must be used.

---

## 9. Setup

1. Each player chooses two Cat cards from the available roster.
2. Each player assigns one cat as Attacker and one as Defender.
3. Place both Cat cards and the Player card face-up.
4. Give each player five Life tokens.
5. Shuffle all Items, Actions and Reactions into one common deck.
6. Each player draws four cards.
7. Each player may play up to one eligible setup card (an Item or Action with a setup-compatible effect). Reaction cards cannot normally be played during setup.
8. Player A takes the first turn.

Cat roles remain fixed during the standard game. Switching cats is not part of the basic rules.

---

## 10. Turn structure

At the start of their turn, a player draws up to two cards, without exceeding the five-card hand limit.

The player then chooses **one** of two options:

### Option A — Attack

- Play up to one Item or one Action.
- Initiate a clash with the opponent's Defender.
- Resolve any eligible Reactions and the clash.

The player may attack without playing a card. Playing a card is optional.

### Option B — Prepare

- Play up to two cards: at most one Item and at most one Action.
- Do not initiate an attack this turn.
- The played cards prepare the player's team for the next clash in which they defend. They must be relevant to that upcoming defensive clash and follow their timing/targeting text.

This creates a trade-off: attack now with up to one card, or give up the attack to prepare with up to two cards.

### Normal play limits

- Maximum one Item played on a turn.
- Maximum one Action played on a turn.
- In Attack mode, play at most one of those cards.
- In Prepare mode, play at most two cards, limited to one Item and one Action.
- Reactions do not consume the normal Item/Action play allowance; they are played only when their trigger occurs.

---

## 11. Resolving a clash

Use this sequence:

1. **Declare the clash:** The active player uses their Attacker against the opponent's Defender.
2. **Apply pre-clash cards:** Resolve any eligible Item and Action effects already played for this clash.
3. **Apply Traits:** Apply all eligible Traits of the active cat and the Player card. A helper's Trait does not apply while that cat is helping.
4. **Choose Clash Powers:** Each side chooses at most one eligible Clash Power (cat or player). Declare the selection before rolling.
5. **Roll base dice:** Roll the appropriate D20 or D12 for attack/defense.
6. **Roll selected ability dice:** If the chosen Clash Power grants D4, D6, D8 or D10, roll that die. If it is a non-dice power, resolve its effect.
7. **Reaction window:** Resolve Reactions as their triggers occur. Reactions that alter a total or cancel an effect must be resolved before the clash is finalized.
8. **Calculate totals:** Add base die, the one selected Clash Power result (if any), and all applicable fixed bonuses.
9. **Determine the winner:** Higher total wins. A tie goes to the Defender.
10. **Apply the consequence:** If the Attacker wins, the defending player loses one Life token. If the Defender wins or ties, no Life token is lost.
11. **Resolve remaining triggered Traits/effects:** Resolve any effects whose printed trigger occurs after the result is known (for example, a Trait that steals an Item even if its cat loses).
12. **Discard used consumable cards:** Discard Items, Actions and Reactions after their one-time effect has resolved, unless a card explicitly says otherwise.

The precise ordering of a Trait that triggers "when attacking" versus an Item/Reaction that can be stolen or cancelled should follow the individual card text. The general rule is to resolve an effect at its stated trigger and before any result it is allowed to change is finalized.

---

## 12. Hand and deck management

### Current recommended prototype values

| Rule | Value |
|---|---:|
| Initial draw | 4 cards |
| Setup play | Up to 1 card |
| Hand limit | 5 cards |
| Draw at start of turn | Up to 2 cards, without exceeding 5 |
| Attack option | Up to 1 Item or Action, then attack |
| Prepare option | Up to 1 Item + up to 1 Action, no attack |
| Reactions | Played when triggered; count toward hand limit |

### Hand limit

A player may never keep more than five cards in hand. If a card effect would put a player above five, follow the card text; otherwise discard down to five at the end of that player's turn.

### Empty-hand recovery (playtest rule)

A proposed recovery rule, inspired by Monopoly Deal, is: if a player starts their turn with zero cards, they draw five instead of the normal up-to-two draw. This is not essential to the core game and should be tested. If it creates too much card flow, remove it and use the normal draw rule.

### Draw pile and discard pile

- All three card types use one common draw pile and one common discard pile.
- Used one-shot cards go to the common discard pile.
- When the draw pile is empty, shuffle the discard pile to form a new draw pile.
- Cards in a player's hand are hidden from the opponent.

---

## 13. Life tokens and winning

Each player begins with five Life tokens.

- When an Attacker wins a clash, the defending player loses one Life token.
- If the Defender wins or ties, no Life token is lost.
- Some Reactions may prevent or reverse a Life-token loss before the clash is finalized, according to their text.
- The first player to lose all five Life tokens loses the game.

---

## 14. Worked example

### Mango attacks Chimli

**Player A:** Mango is the Attacker.  
**Player B:** Chimli is the Defender.

Assume:

- Mango has D20 attack.
- Mango's Kaccha Mango Bite grants D6 when attacking a KITTEN.
- Mango's player chooses a D4 Clash Power if eligible.
- Mango has a Food item giving +1 to this attack.
- Chimli has Helping Hand, allowing her to use her companion's D20 Defense die instead of her own D12.
- Chimli has a Cardboard Box giving +2 generally or +3 for a KITTEN.

Example rolls:

| Side | Calculation | Total |
|---|---|---:|
| Mango using Kaccha Mango Bite | D20 roll 5 + D6 roll 2 + Food +1 | 8 |
| Mango using the player's basic power instead | D20 roll 5 + D4 roll 3 + Food +1 | 9 |
| Chimli | Borrowed D20 roll 3 + Cardboard Box +3 | 6 |

Mango must choose between the cat's D6 Clash Power and the player's D4 Clash Power. The two ability dice cannot be combined. For the rest of this example, assume Mango chooses Kaccha Mango Bite, giving Mango a total of 8 against Chimli's 6.

B may then play **Momma to the Rescue** because the defending cat would lose:

- Chimli is a KITTEN, so the card grants +5.
- Chimli's revised total is 11.
- If A plays **Spray Bottle** and its target condition is met, Momma to the Rescue is cancelled.
- B may play an eligible Reaction such as **Just Say Meow!** to cancel Spray Bottle, if the card text permits.

Only after the Reaction window closes is the clash finalized. If Chimli's final total is at least Mango's, B loses no Life token. Otherwise, B loses one Life token.

**Note:** This example illustrates the timing and interaction. The exact card values and ability eligibility should be checked against the final printed card text during playtesting.

---

## 15. Optional mode: Cat Showdown (Top Trumps)

Cat Showdown is a separate game mode using the Cat cards. It does not use Life tokens, Items, Actions, Reactions, Player Traits or Clash Powers.

Each Cat card has four scores, usually from 1 to 10:

- Attack
- Defense
- Cuteness
- Chaos

### Suggested rules

1. Shuffle the Cat cards and distribute them as evenly as possible among players.
2. Each player keeps their cards face-down in a pile.
3. Each player looks at their top card without showing it to the others.
4. The starting player chooses one of the four attributes.
5. Everyone reveals their top card.
6. The highest score wins the revealed cards and places them at the bottom of their pile.
7. The winner chooses the attribute for the next comparison.
8. If scores tie, set the tied cards aside. The winner of the next comparison takes the set-aside cards too.
9. The game ends when one player has collected all the cards (or when the group agrees to stop and the player with the most cards wins).

Keep Cat Showdown stats separate from Battle combat dice. A cat's Top Trumps Attack score does not replace its D20/D12 Attack die.

---

## 16. Starter examples and card-design guidance

### 16.1 Example cat identities

These are thematic directions, not mandatory rules for every cat of that type.

- **Orange cats:** Powerful attacks, food obsession, distractibility and chaotic behaviour.
- **Black cats:** Sneaky, mysterious, evasive or lucky interactions.
- **Kittens:** Weaker independently, but benefit from companions, rescue effects and kitten-specific Items.
- **Grumpy/adult cats:** Potentially defensive, stubborn or difficult to distract.

Do not add automatic bonuses merely because a cat belongs to a type. Express its identity through its printed stats, Trait and Clash Powers.

### 16.2 Example item/action/reaction design values

| Category | Standard numerical range | Design role |
|---|---:|---|
| Item | +1 general; +2 conditional; rare +3 | Basic, consumable bonus |
| Action | +2 general; +3 conditional | Proactive trick before clash |
| Reaction | +2 general; +4 to +5 narrow trigger | Rescue, interruption or reversal |
| Player basic Clash Power | D4 | Repeatable, conditional player help |
| Cat Clash Power | D6 | Broad signature ability |
| Cat specialized Clash Power | D8 | More specific signature ability |
| Player special Clash Power | D10 | Once-per-game dramatic help |

These are starting balance targets, not final proven values. Fixed bonuses stack with the selected Clash Power, so combinations need to be tested. Be especially careful with D8 plus a conditional +2/+3 card.

### 16.3 Card wording template

Use consistent wording on every card:

**Name**  
**Type:** Item / Action / Reaction / Trait / Clash Power  
**Timing/Trigger:** When it can be used.  
**General effect:** What it does in the ordinary case.  
**Special condition:** A separate conditional row or line with the enhanced effect.  
**Duration:** Usually this clash; specify otherwise.

For Items, Actions and Reactions, design cards to work with a broad range of cats. Use general effects plus tag-based enhancements (for example, any cat gets +1, but a KITTEN gets +2) rather than designing a card that only one named cat can use.

---

## 17. Rules to test and decisions still open

The following are current recommendations or unresolved details. They should be settled through playtests rather than treated as immutable rules.

1. **Five-card hand limit:** Current recommendation is five, with four cards drawn during setup and up to two drawn at the start of each turn.
2. **Empty-hand recovery:** Test drawing five cards when starting a turn with zero cards. Remove it if it makes card flow too generous.
3. **Reaction-chain limit:** A suggested starting limit is three Reactions in one reaction sequence. Test whether that is enough for funny reversals without prolonging clashes.
4. **Reroll limit:** Suggested rule: each die can be forced to reroll once per clash; the new result must be used.
5. **Prepare mode:** Test whether playing one Item plus one Action while sacrificing the attack is balanced and whether prepared cards clearly apply to the next defensive clash.
6. **Action/Item use duration:** The current default is one clash, then discard. Any persistent equipment should explicitly say so.
7. **Item bonus values:** Start with +1 general and +2 conditional. Use +3 very sparingly.
8. **Action bonus values:** Start with +2 general and +3 conditional. Disruptive Actions should usually have no additional numerical bonus.
9. **Reaction values:** Start with +2 general and +4/+5 for narrow, thematic triggers such as rescuing a KITTEN.
10. **D8 frequency:** Make its condition noticeably more specific than D6, but not so rare that the power is never used.
11. **No negative modifiers:** Preserve the no-subtraction rule. Use reroll, disable, cancel or replace effects instead.
12. **No maximum-roll clash mechanic:** The earlier maximum-roll cancellation idea has been removed from the current rules.
13. **No cat switching:** Keep two fixed cats in the standard mode. A reserve-cat/switching variant can be explored later, but is not part of the core game.

---

## Quick-reference summary

- **Players:** 2
- **Cats per player:** 2 (one Attacker, one Defender)
- **Life:** 5 tokens per player
- **Common deck:** Items + Actions + Reactions
- **Setup draw:** 4 cards; play up to 1 eligible Item or Action
- **Hand limit:** 5
- **Draw:** Up to 2 at the start of your turn, without exceeding the hand limit
- **Turn choice:** Play up to 1 card and attack, OR play up to 2 cards (at most 1 Item + 1 Action) and skip the attack
- **Base dice:** D20 or D12
- **One Clash Power per side:** D4 / D6 / D8 / D10 or a special effect
- **Traits:** Automatic, non-numerical interactions; no direct combat bonuses
- **Items:** Consumable fixed bonuses, normally +1 or +2
- **Actions:** Played before clash, normally +2 or +3 if conditional
- **Reactions:** Played when their trigger occurs; may rescue, interrupt or reverse an effect
- **No subtraction:** Debuffs use reroll, disable, cancel or replace
- **Tie:** Defender wins
- **Win:** First player to lose all five Life tokens loses

