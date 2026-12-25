# PokeAether field notes

A running log of player-observed mechanics, progression, encounters, economy, and bugs. Treat observations as specific to the tested route, day, build, or playthrough unless confirmed more broadly.

## Current owned Pokémon

Player-reported roster (December 25, 2026):

1. **Jangmo-o** — shiny; Hidden Ability **Overcoat**. Starter.
2. **Rattata**
3. **Mankey**
4. **Pidove** — caught on Friday; its idle wing animation is visibly broken/T-posing, while other observed animations (including Gust) work.
5. **Sentret**
6. **Pidgey**
7. **Spearow**
8. **Psyduck**
9. **Mareep**

This is the currently reported owned roster, not a complete list of species encountered. Update when catches, releases, trades, or evolutions change ownership.

## Current playthrough

- Starter: **Jangmo-o**, obtained from the Mystery Ball given to Professor Oak by Dadinho.
- Starter is **shiny** and has its Hidden Ability, **Overcoat**. Whether shiny starters are guaranteed or randomly rolled is unknown.
- Jangmo-o learned **Dragon Tail** at level 8. The move was observed at **60 base power / 90 accuracy**.
- In wild battles, Dragon Tail did **not** end the encounter or force the wild Pokémon out, allowing it to be used for grinding. Treat this as observed behaviour; whether intentional or a bug is unknown.
- Held-item setup: Jangmo-o holds the **Lucky Egg**; another party member holds the **Exp. Share**. The Exp. Share is a held item, not an automatic party-wide feature.
- Other catches noted: a level 5 Rattata (used as a safer backup) and a level 3 Mankey (caught for a quest).
- A Friday Pidove was caught. Its idle animation has broken wing positioning / a T-pose, but its other observed animations—including Gust—work normally.

## Opening and presentation

- The game reworks Kanto's music, overworld visuals, and overall style.
- The opening differs from the classic sequence: the player walks to Oak's Lab, where Oak is already waiting.
- Dadinho gives Oak a Mystery Ball for the player to choose a starter from.
- Blue chose Bulbasaur and initially refused to battle, saying: "A rookie isn't worth my time!"
- Room changes were observed to happen instantly, without a transition animation.
- The starter-generation selector appeared to use a default Godot choice-box UI.
- A terminology setting offers official English names or alternate/"translated" names (example observed: "Snowoli").

## Encounters and level behaviour

### Route 1

- Common encounters observed: **Pidgey, Rattata, and Sentret**.
- Encounter tables appear to rotate by weekday:
  - **Wednesday:** Starly appeared.
  - **Friday:** Pidove appeared instead of Starly.
- Testing Route 1 at night did not change the displayed encounter list. No night-specific Route 1 encounters have been confirmed.
- Do not assume the weekday rotation or lack of night variants applies to every route.

### Route 22

- **Doduo** was observed as an early encounter on Route 22, before the first grass patch.
- The first Route 22 trainer, Caleb, was a significant early-game challenge.

### Scaling observations

- A Route 1 wild Rattata reached level 6, higher than the earlier encounters seen on that route.
- Youngster Liam's Rattata was level 4 in the first observed battle and level 7 on rematch. The player concluded trainer battles scale with player progression; exact scaling rules are not yet documented.
- Keep wild-encounter level ranges separate from trainer scaling until tested independently.

## EV training

- The EV system was noted as matching the general system the player wants for their own game and PokeOne.
- A **252 / 252 / 6** spread is supported/usable. The player uses the six-point remainder in a third stat rather than leaving it unallocated; the small spread can produce its stat increase before level 100 (estimated around level 75, depending on stat and rounding).
- Sentret gives **1 Attack EV**, not HP. The player initially remembered it as an HP-yield species; Pokémon Database was checked and confirmed Attack.
- Pidgey and Rattata were being used for Speed EV training during the opening grind.

## Quests and items

- **Dadinho's starter quest:** raise the starter to level 10. Reward: **Exp. Share**, which is a held item.
- **Slowpoke Master quest:** catch a Mankey. Reward: **Lucky Egg**.
- **Thieving:** a questline involves pickpocketing. The player obtained the **Thief TM** and a **Team Rocket outfit** through this progression.
- Viridian City has a jail. The exact arrest / punishment mechanics have not yet been tested.
- The player was able to earn enough money during the early thieving progression to buy the Thief TM and Team Rocket outfit.

## Currency, membership, and shops

- **Aether Gems** are the paid currency.
- New accounts start with **1,200 Aether Card Credit**. The player estimated 1,200 Aether Gems at approximately **US$10**.
- Aether Card Credit can buy almost all the same things as Aether Gems, but items bought with Card Credit cannot be traded.
- A two-month membership can be purchased using free currency. Perks observed/listed:
  - 5% shiny-odds increase (whether this is relative or additive has not been verified).
  - Half-price region travel.
  - Two free Aether Anchors.
  - 5% discount at NPC shops.
  - A chat tag.
- The outfit shop included an outfit the player liked that was restricted to female characters.
- **Aetherite** was encountered as another currency. Its exact acquisition methods, uses, and shop restrictions need in-game verification before being treated as established facts.

## Battle gimmicks and Pokédex

- Mega Evolution and Z-Moves were identified as supported in the game's guides during an earlier research pass.
- The player saw **Lunala** in the Pokédex. A Pokédex entry does not establish that it is currently obtainable.
- Dynamax / Gigantamax and Terastallization have not been confirmed.

## Open questions / verify later

- Are shiny Mystery Ball starters guaranteed, or was the shiny Jangmo-o a random roll?
- What exactly does Aetherite buy, and how is it earned?
- What is the precise shiny-odds effect of membership's 5% bonus?
- Do other routes have night-specific encounters even though Route 1 did not?
- What are the complete weekday encounter rotations across Kanto?
- What are the exact trainer and wild-encounter level-scaling rules?
- Is Dragon Tail's failure to end wild battles intentional or a bug?
- What are the exact jail rules and consequences for thieving?
- Is Lunala obtainable, and by what method?

## Notes policy

- Distinguish player-observed behaviour from official documentation, assumptions, and speculation.
- Preserve route, weekday, level, and playthrough context for encounter observations.
- Do not promote one route's encounter behaviour into a game-wide rule without further testing.
- Update this file as new discoveries are made; keep the repository root README as a concise index.
