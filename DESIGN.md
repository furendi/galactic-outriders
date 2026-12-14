# Galactic Outriders: game design document

Dec 14, 2026 · @fur

## Overview

A mission-based sci-fi roguelite for perchance.org where you captain a ship, recruit and romance a crew, and live with your choices. The player is a mercenary and explorer working for an organization that shares the game's title: **Galactic Outriders**.

**Tags used in this doc:** *(Suggested)* marks an idea added to your playthrough. Keep, change or cut it. All numbers are starting values to tune in playtesting.

**Inspirations:** Slay the Spire (expedition structure and risk) and tabletop D&D (freedom of choice with real consequences).

All recruitable characters are women, adults in their mid to late 20s, and generation prompts always state their age. The General is also a woman.

**Design pillars** *(Suggested)*

- **Freedom with a price:** you can rob, bargain, fight or walk away, and the world remembers.
- **Crew first:** characters matter in combat, in dialogue and between missions.
- **Every expedition is a gamble:** loot is only yours once the mission is complete.
- **Never wait on the AI:** generate ahead, and always have a written fallback.

## Game loop

The game runs as one tutorial, then a repeating cycle of HQ, expedition and return.

&#91;embedded content: game loop · tutorial, expedition cycle, HQ\]

### First playthrough

1. **Main menu:** the title, a name box and a Start button. *(Suggested)* A Continue button appears when a save exists.
2. **Loading screen:** generates the opening AI assets and text.
3. **Meet the General:** on a top-down map, the General introduces themself and explains the basics.
4. **First pull (free):** three characters appear and you choose one.
5. **Bonding:** talk and flirt until the bar is full. The character then joins you.
6. **Your ship:** a top-down tour and a first room customization.
7. **Cockpit:** place your crew into three slots.
8. **First expedition:** pick one of two or three offered by the General.

### Each expedition

1. Compare missions by general loot, difficulty and distance (number of levels).
2. Select one, fade to black, and you are underway.
3. Explore the ship and talk to crew, or go to the cockpit and fast travel. Fast travel unlocks once the next area is generated.
4. Arrive at an area and choose how to handle it.
5. Return to the ship and repeat until the final area is finished.
6. Return to HQ and keep the loot.

Fleeing a battle, losing one or choosing to return to HQ fails the mission, and all expedition loot is lost.

### Long-term progression

There is no ending. Two things keep the game going:

- **Character missions:** personal stories that open as crew spend more time with you.
- **Rank missions:** bigger periodic missions that raise your captain rank, which can unlock new areas and make all crew stronger.

## Characters and relationships

Characters come from gacha pulls, and you must win them over before they join a mission.

### Gacha *(Suggested beyond the free first pull)*

- A pull shows three candidates and you keep one. The other two leave.
- Pulls cost **Recruit Tokens**, earned in game only.
- There is no rarity. Every captain rank gives +10% to stats (not Energy), for crew you already have and for new applicants.

### What a character is made of *(Suggested)*

| Part | Example | Used for |
| --- | --- | --- |
| Identity | Name, adult age, backstory | Dialogue and portraits |
| Personality | Many traits, merciful, greedy, compassionate, hotheaded, etc. | Reactions to your choices |
| Likes and dislikes | Honesty, danger, small talk, sexual positions and boldness | Flirt bar and dates |
| Combat role | Vanguard, Gunner, Medic, Tech | Battle moves |
| Captain ability | Takes effect in the main slot | Team strategy |

### Bonding (recruitment)

The **Flirt bar** runs from 0 to 100 and fills once per character. Each thing you say gets a reaction, and the pink bar simply moves, with no popup.

| Reaction | Flirt points |
| --- | --- |
| Loved | +10 |
| Liked | +5 |
| Neutral | +3 |
| Disliked | −5 |
| Offended | −10 |

At 100 the character is **Bonded** and in a relationship with the captain.

I want the player to only reply by their own text. Also at every 25% the flirt bar freezes and the player selects an option to prompt the AI to generate an image of what is currently going on (either an exact image or the ai has it's own interpretation the message and turns it into a bigger better prompt. The character's sprite can change during the bond scene, starts at fully clothed, can then take it off to reveal bikini, and then take that off to be fully nude (the character does not put these back on until the flirting scene is finished) This is not always going to happen but when the player does pull a character these sprites should also be generated.

### Trust and Bond (after recruitment)

Both run from 0 to 100. *(Suggested split)*

| Meter | Measures | Raised by | Lowered by | Unlocks |
| --- | --- | --- | --- | --- |
| Bond | Affection | Talking, gifts, dates | Neglect, insults | Romance scenes, sex invitation and accepting |
| Trust | Faith in your judgment | Choices matching their traits, finishing missions, saving from getting kidnaped by pirates (future feature) | Choices against their traits, fleeing, losing battles | Stronger captain ability, personal quest |

At very low Trust a character may refuse an order or ask to leave. At low Trust or Bond she refuses to spend the night, because she does not trust her captain. *(Suggested)* Talking on the ship counts once per character per leg, so meters cannot be farmed.

### How far romance goes

Depends on the choices the player makes but it can go as far as sex scenes, the characters are supposed to be in a relationship with the player after they have bonded so it would make sense.

### Jealousy

Crew can grow jealous of each other. It is somewhat rare and can be talked out. The captain is generally expected to love and take care of all of them.

### The General

The General has her own Trust and Bond meters. *(Suggested)* General Trust unlocks harder, better-paid expeditions. General Bond unlocks story about the organization and small perks, such as one free mission reroll.

She can be romanced, but it is very difficult and far less obvious than with crew. Only at very high Trust and Bond may she invite the captain into her office for private, spicy moments.

## Ship and HQ

The ship is your mobile home during expeditions, and HQ is where you spend what you bring back.

### Ship

A top-down grid that you extend and upgrade. *(Suggested rooms and effects)*

| Room | Upgrade effect | Activity |
| --- | --- | --- |
| Cockpit | See further ahead on the route | Crew slots, fast travel |
| Crew quarters | Larger roster, at max 6 in the ship (the rest should be "training" at HQ) | Private conversations, spending time together, sleeping together, bonding, bathing together, etc. |
| Med bay | Crew heal more between areas | Treat injuries |
| Workshop | Better weapon and gear upgrades | Modify equipment |
| Cargo hold | More loot capacity | Inspect loot |
| Lounge | Bonus to Bond gains | Group scenes |

### Crew slots

- **Main slot:** directly in front of you. This character's captain ability is active.&#32;
- **Two side slots:** fight alongside, without a captain ability.

The main slot will have a visible sprite in front of the character while they choose the next area:

Prompt: (NAME is a sexy BODY woman. She has HAIR. She is wearing a fullybody skintight futuristic COLOR latex bodysuit with COLOR EXTRA. Highangle, ass focus, backshot, pointing straight in front of the POV, standing prone on all fours. Simple white background. (seed:::484294010) (guidanceScale:::30)) everything in all caps is dependant on the character.

### HQ

HQ opens fully after your first return.

| Place *(Suggested)* | What you do there |
| --- | --- |
| Command office | Report to the General, take missions |
| Recruitment bay | Gacha pulls and bonding |
| Armory | Buy weapons and gear |
| Shipyard | Buy rooms and ship upgrades |
| Market | Sell loot, buy gifts |
| Cantina | Rumors, side jobs, faction contacts |

### Dates

Take a bonded character to a place in HQ to improve your relationship. *(Suggested)* One date per return. It costs credits, plays as a short scene where you type your replies, and pays more Bond when the location matches their likes.

## Expeditions and areas

An expedition is a chain of areas ending in a final one, and each area has hidden numbers that decide how your choices land.

### Route *(Suggested)*

Short runs are 4 levels, medium 6, long 8. Each level offers two or three areas to head for, as in Slay the Spire.

| Area type | What happens |
| --- | --- |
| Battle | Hostile crew, creatures or patrols |
| Shop | Traders you can buy from, haggle with or rob |
| Scavenge | Wrecks and ruins: more searching means more loot and more risk |
| Mystery | Unknown events, including black-market shops with skewed prices and items found nowhere else |
| Shady saloon | Special deals and exclusive side missions, reached only by talking well |
| Pirate attack | A surprise fight that can never be talked out of |
| Final | The mission objective and its boss or dilemma |

### Area stats *(Suggested)*

| Stat (1–10) | Affects |
| --- | --- |
| Threat | Enemy strength |
| Temper | How hard it is to talk them down |
| Alertness | How hard it is to rob or sneak |
| Wealth | Size of the loot |

Each area also has an owning faction, which decides whose reputation changes.

### Your options

| Option | How it resolves | Risk |
| --- | --- | --- |
| Battle | JRPG combat | Losing ends the expedition |
| Negotiate | Talk check against Temper | Failure can raise Temper or start a fight |
| Rob *(where there is something to take)* | Check against Alertness | Being caught costs reputation and may start a fight |
| Leave | Skip the area and move on | No loot from it; some factions remember |

*(Suggested reading of your rule)* **Leave** skips an area and the expedition continues. **Flee** happens inside a battle and ends the expedition.

### Checks *(Suggested)*

Show the success chance before the player commits. Start at 50%, then add or subtract for the area stat, faction reputation, crew traits and how good your argument is. Clamp it between 5% and 95%. Success and failure both continue the story.

### Pirates and kidnapping

- Pirates appear in really dangerous missions, and also once you have more than 6 recruited characters.
- Losing to them gets one party member kidnapped and opens a side mission to rescue her.
- The rescue has no real urgency.
- Crew never die. Kidnapping is the worst that can happen to them.

## Combat

Combat is turn-based JRPG style with moves and abilities. Everything below is *(Suggested)* detail.

### Setup

- Your side: up to three crew. The captain commands and does not fight.
- Enemy side: one to four foes, or a boss.
- Turn order follows Speed.
- Enemies show their **intent** (attack, guard, charge) before you act, so choices are tactical.

### Stats and moves

Each fighter has HP, Attack, Defense, Speed and Energy.

| Move | Cost | Source |
| --- | --- | --- |
| Basic attack | Free, restores 1 Energy | Every fighter |
| Three skills | 1–3 Energy | Combat role and weapon |
| Guard or item | Takes the turn | Every fighter |

The captain's role is commanding the team. *(Suggested)* One **Command** per round, such as focus fire, swap the main slot or use an item.

### Roles

| Role | Job |
| --- | --- |
| Vanguard | Draws attacks, shields allies |
| Gunner | High single-target damage |
| Medic | Heals and removes effects |
| Tech | Stuns, hacks and weakens |

### Ending a battle

- **Win:** loot, and crew keep their current HP into the next area.
- **Talk it out:** a Negotiate action mid-fight, easier when enemies are hurt. Never works on pirates.
- **Flee or lose:** the mission fails. Crew are never killed. *(Suggested)* They come home injured.

## Reputation, loot and consequences

Loot can be lost, but what people think of you stays.

### Faction reputation

Each faction tracks you from −100 to +100. *(Suggested factions, placeholder names)*

| Faction | Values | Friendly perk | Hostile cost |
| --- | --- | --- | --- |
| Trade Combine | Profit, contracts | Shop discounts | Higher prices |
| Void Corsairs | Strength, loyalty | Safe passage | Ambushes |
| Frontier Settlers | Mercy, help | Rumors and supplies | Refuse to talk |
| Core Authority | Law and order | Better missions | Bounty hunters |

*(Suggested)* Helping one faction can cost you with its rival. Robbery only counts fully when witnessed.

### Currencies *(Suggested)*

| Currency | Spent on |
| --- | --- |
| Credits | Gear, gifts, dates |
| Ship parts | Rooms and upgrades |
| Recruit Tokens | Gacha pulls |

### What survives a failed mission

| Lost | Kept |
| --- | --- |
| All loot from this expedition, including items bought during it *(Suggested)* | Loot already banked at HQ |
| Mission reward | Reputation, Trust and Bond changes *(Suggested)* |
|  | Bonded crew, injured until treated *(Suggested)* |

## Perchance technical plan

The code should own every number and rule, and the AI should only write words and draw pictures.

### Platform limits to design around

These come from third-party write-ups, so test them in a small prototype.

| Limit | Design response |
| --- | --- |
| A text request can take up to 60 seconds ([text plugin notes](https://skills.lc/JooduG/gemini/joodug-gemini-config-skills-text-skill-md)) | Generate one level ahead, in the background |
| Concurrent requests are limited and extra ones queue (same source) | Run a priority queue, not one big batch |
| A per-user quota can return an error ([overview](https://perchance-ai.io/)) | Keep written fallback text and placeholder art |
| The same seed and prompt give about the same image ([image plugin notes](https://skills.lc/JooduG/gemini/joodug-gemini-config-skills-image-skill-md)) | Generate each portrait once and save it |
| Portraits can have their background removed (same source) | Layer characters over ship and area art |
| Saves in Perchance's chat tool stay in the browser ([overview](https://perchance-ai.io/)) | Save locally and add Export and Import |
| Perchance's terms require users to be 18 or older ([overview](https://perchance-ai.io/)) | Keep characters adult and set the romance content level |

### Loading screen

Generate only what the tutorial needs: the General, three candidates with portraits, and opening lines. Everything else generates while the player reads, explores or customizes.

### Building blocks

- **Text:** `ai-text-plugin`, for dialogue, event descriptions and reaction ratings.
- **Images:** `text-to-image-plugin`, for portraits and backgrounds.
- **Saves:** `kv-plugin` or the browser's IndexedDB.
- **Maps:** simple HTML grid or canvas, with hand-made tiles rather than AI images.

*(Suggested)* Ask the AI for short labeled fields, check them in code, and retry once before using the fallback.

### Art style and screens

Portraits are anime, and the interface has a futuristic feel on both phones and computers. This style text goes at the end of every image prompt:

((guidanceScale:::30), art in the style of atey ghailan, painterly anime style at pixiv, art in the style of kantoku, in art style of redjuice/necömi/rella/tiv pixiv collab, your name anime art style, masterpiece digital painting, exquisite lighting and composition, inspired by wlop art style, 8k, sharp, very detailed, high resolution, illustration.

Overall, it's an absolute world-class masterpiece painterly anime-inspired digital art. It's an aesthetically pleasing painterly anime-inspired digital artwork with impeccable attention to detail and impressive composition.)

## Build order and open questions

Build a small playable slice first, then widen it. *(Suggested order)*

1. Menu, loading screen and saving.
2. One character: generation, portrait, bonding chat.
3. Combat with placeholder enemies.
4. One short expedition with all the area options and the fail rule.
5. Ship, crew slots and HQ.
6. Reputation, dates, gacha, upgrades and balancing.
7. Pirates, kidnapping and rescue missions.

### Questions for you

- [ ] Bond now unlocks romance scenes, so what unlocks the ultimate move in combat?

The ultimate move is removed.

- [ ] Is kidnapping in the first version? The Trust table still calls it a future feature.

Kidnapping will be added slightly after the main systems are going to be made. Not that it will be "far into the future or anything like that"

- [ ] Do pirates need a dangerous mission and more than 6 recruits, or is either enough?

Both

- [ ] Does fleeing a pirate fight also get someone kidnapped?

No, fleeing should not allow for kidnapping

- [ ] Is the captain's gender stated anywhere, or left open?

Left open
