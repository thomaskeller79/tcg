# Champions (Pillar 7)

*Each player is embodied on the board by a single Champion: an avatar that summons creatures, casts spells, and channels magic — and that **evolves between games** along branching paths. Provisional term "Champion" (candidates: Channeler, Champion; not "Commander").*

**Decisions:** D2, D9, D48, D49, D76, D77, D103, D114, D116, D117, D134 (`history/decisions.md`)

---

## Concept
- Each player **chooses one Champion** before a match (like MTG's Commander in spirit, but as an **on-board avatar**, not a card in the deck).
- In-match the Champion is a **persistent entity on the board** that: summons units, casts spells, channels resources/energy, and uses a set of **Champion abilities**.
- Between matches the Champion **levels up** when designed conditions are met, unlocking growth along **branching paths**.
- The Champion likely shapes deckbuilding identity (which cards/factions your deck may include) — ties into the faction-structure hook.

## Two distinct layers (keep them separate!)
| Layer | Lives where | Contents |
|---|---|---|
| **In-match Champion** | Inside the deterministic core | Board entity: position, HP, abilities available *this match*, resource channeling. Just another (special) unit/card type the engine simulates. |
| **Meta progression** | **Outside** the core, in a meta-layer | Level, XP/conditions met, chosen path, unlocked abilities. Persists across matches. **Mutates the Champion definition between games.** |

> **The core consumes a fully-resolved Champion *loadout* as input.** It never runs progression logic. This preserves determinism, replays, netcode, and testability (see PLAN §6). Progression is a separate system that produces the loadout the core plays with.

## In-match: what a Champion is
- A special **card type / board entity**, one per player, placed at match start on its **home tile** (usually a landmark terrain, but not a special *objective* — see win condition). Placement is a Setup event, not a Cast — see `setup.md`.
- Has the same stats as a Creature: **Power, Health, Energy** (D103). **It is attackable, and its falling loses the game** (D9). There is **no separate Base** — the Champion *is* the objective.
- **Flavor / role.** The world is saturated with mana; only **channelers** can draw it from the land and turn it into magic. A Champion's job is to *channel*, not to fight. It is simultaneously the **economic root** (D8), the **win condition**, and the **most exposed piece** — one entity carrying all three roles is what makes its every decision tense.
- Has **Champion abilities**: activatable signature powers, gated by Energy (below) and possibly extra mana cost. Each carries a **Speed** (Slow/Quick/Reactive/Instant, D45); default is **Slow** (own Action phase only, Pending empty) — no Champion-specific timing rule, same mechanism as any other Actor's abilities.
- 🪝 Abilities, stats, and channeling are the same **effects / queries / modifiers** as everything else (pillars 5). A Champion is not a bespoke subsystem — it's a card type with persistent identity.

## The Champion action economy — mana + Energy (D9)
The Champion runs the **same two-resource shape as a creature** — there is no bespoke "Channel" resource. Mechanically it's a special *kind* of creature (a king-like piece: exactly one per side, and the game ends when it falls), not a third action/combat model, per pillar 5's "no bespoke subsystems":

| Resource | Topology | Spent on |
|---|---|---|
| **Mana** | its own pool, the whole army's mana access — however much is bonded & connected (D8) | casting spells, summoning units — **many** actions/turn |
| **Energy** | private, refills each turn (same shape as a creature's Energy, D10) | the Champion's own actions — draw, bond, move, fight, activate abilities |

**Mana credits live.** A bond's mana isn't summoning-sick — the instant a bonded terrain is reachable, its production credits directly to the Champion's pool via its own drawn-this-cycle flag (D77, `resources-terrain.md`), no Refresh-phase delay. **Default match setup:** both Champions start **pre-bonded to their own home tile** — 1 mana is already available turn 1. Combined with the realm constraint below, a fresh Champion is *already rooted* from turn 1: its first move costs `2En` and stays inside its one-tile territory unless it pays `0En` to Collapse Network. This pre-bond is kept deliberately (D77) — it speeds up the opening, and it means rushing the Champion out of its own realm always costs a Collapse Network first, from turn 1 on.

**First-turn Energy asymmetry (D114):** at Setup each Champion's Energy become at least **4** (placeholder; exact number is a tuning-pass question). The asymmetry between going first and second comes from Setup being Champion A's first Refresh and Beginning phases: Champion A gets no recharge on turn 1, while the second Champion's own first turn, later the same round, refreshes fully as normal — a first-move-advantage balancing lever. See `setup.md`.

**Default Energy actions** (baseline example: **7 Energy**; the exact numbers, and the full signature-ability list, are still open — this fixes the *shape* of the economy, not its content):

| Action | Cost | Notes |
|---|---|---|
| **Draw a card** | `5*En` | *Replaces* the automatic per-turn draw entirely — no longer a free simultaneous Refresh-phase step. Skippable, but powerful enough that skipping should be rare. |
| **Bond a terrain** | `2*En` | The D8 "up to once per turn" bonding limit, expressed via the `*` once-per-turn cost flavor (below) instead of a dedicated Channel. |
| **Move** | `2En`, only onto a hex that is itself part of the bonded network, while a network exists · `1En`, unrestricted, once disconnected | A hard lock confined to the Champion's own territory, not a cost differential — see the realm constraint below. `2En` is set at twice the generic `1En` Move (D134). |
| **Collapse Network** | `0En` | Drops every current bond outright (not a pause — they're gone, re-bond from scratch). The escape valve for the Move lock above. |
| **Attack** | `6~En` network-active · `3~En` if disconnected | Disconnected, the generic Actor default (D49, D116); the connected `6~En` is set at twice it (D134). Still expensive relative to the 7 Energy baseline — keeps "fighting is the rare, costly line." Like a Creature's default attack, a Champion that attacks can't act again this turn; leftover Energy stays for defending. |
| **Defend** (retaliate) | `2~En` network-active · `1~En` if disconnected | Disconnected, the generic default (D116, D117); the connected `2~En` is set at twice it, like Move and Attack (D134) — it defends through the exact same mechanism as any creature: once per opponent turn while it has Energy. A Champion that spent all its Energy in its own turn can't defend until its next recharge. |
| **Champion abilities** | typically `2–5En` | On top of the above; may still carry an additional mana cost. |

**Connected and disconnected costs are two printed values (D134).** The connected Move, Attack and Defend costs are values of their own, set at twice the generic defaults; if the generic defaults change, revisit them. A cost modifier (e.g. Sucking Mire's "Move abilities that target this terrain cost 1 more Energy") adds on top of whichever value applies.

**The `*` cost notation.** `x*En` = spend exactly `x`, but this specific action may be used **at most once per turn** (D176; tracked on the permanent, not read from the Aether, D181), regardless of leftover or later-refilled Energy — distinct from `x!En` ("drain all remaining Energy") and `x~En` ("no more abilities this turn"), see `economy.md`. `!` was rejected for Draw/Bond because it drains the *whole* pool, which would make it impossible to draw *and* bond in the same turn — a combo this design wants to keep open.

**Corollary: a cleaner start of turn.** Since Draw is a paid Action-phase choice instead of an automatic step, the start of a turn is left with exactly the two jobs a phase machine should have there, one phase each (D177) — Refresh ends last turn's effects and refreshes resources (invisible to the players; nothing to decide), Beginning fires start-of-turn triggers. See `overview.md` §3.

**The tension.** There's no hardcoded "pick one of {bond, act, ability}" — it's an open resource-allocation puzzle: `move + fight`, `move ×3`, `move + draw`, `draw + bond`, `bond + move ×2`, `bond + fight`, ability combos, and more, many of which can be the right call depending on the situation.
- The classic ramp-vs-spend tension **re-emerges on its own**: `Draw (5) + Bond (2)` exactly equals the 7 Energy baseline, so "can't do everything" falls out of the numbers rather than being a hardcoded rule.
- **Watch-point:** `Attack (6, network-active) + Bond (2)` totals 8, one over the 7 Energy baseline — so a network-bonded Champion can't both Bond and attack in one turn (Bond would have to come first anyway, since `~` ends its actions for the turn; disconnected, Bond 2 + Attack `3~En` fits, leaving 2 Energy for defending). Whether that's desirable or the 7 Energy baseline needs adjusting is a playtest question.
- **Expectation, not a rule:** because fighting risks damage for no guaranteed return while draw/bond are safe value, combat-involving lines are expected to be comparatively rare by default — consistent with "a Champion's job is to channel, not to fight" (Concept, above), not something enforced by an explicit restriction.

**The realm constraint.** The Champion is the **root** of its network; mana flows from a bonded terrain only along an unknotted path (D121) **to the Champion's current tile**. While the network is currently connected (at least one bonded terrain has a path back to the Champion's tile — the same check that decides a cut, so knotted terrain still counts as connected, D122; since a root whose own tile loses its bond is cut entirely, this is simply: **the Champion's own tile is bonded by itself**, D126), the Champion is *confined* — legal moves are only onto hexes that are **themselves already bonded**, each costing `2En`. It may reposition anywhere within its own claimed territory, but may never step onto ground it hasn't bonded while still connected. To go anywhere else, it must first use **Collapse Network** (`0En`, any time, no cost gate) — which **drops every bond outright**, not a reversible pause — after which it moves freely and cheaply, `1En`, unrestricted, like an ordinary creature. A Champion that never bonded, or whose network was cut entirely, has no network and is never confined. A fully knotted Champion still has its network, so it stays confined — the only way out of the realm is Collapse Network. This yields the "walking channeler": shuffle within your own realm at `2En` a hex, or spend `0En` to cut it loose and move cheaply into open territory — a real, deliberate decision rather than a side effect of an ordinary move. Two earlier, looser drafts of this rule were tried and rejected — see `history/playtest-variants.md`.

**Tuning target (not a structural fix):** bonding has **diminishing returns** while abilities **scale with mana**, so the ramp→act crossover is real but should stay *contestable* — pressure pulls it earlier, a greedy engine plan pushes it later.

**Escape valves live in cards, not the base rule.** "Gain extra Energy," "this ability costs no Energy," "may bond twice," etc. are card effects (pillar 5), same as for any creature.

🪝 Champion Energy is a **per-turn resource query** (default budget = 7, tuning) and each action is an **effect** — extra Energy, free abilities, "may bond twice," reactive (instant-speed) abilities are all data, exactly like a creature's Energy.

**Open — content, not shape:** the Champion's actual signature-ability list, exact Energy costs, and how Champion defense/retaliation works in full (see Open questions, below) are not yet designed.

## Meta: progression & paths
- **Leveling:** the Champion gains levels when **conditions** are met across matches (conditions TBD — design task). Not within a single game.
- **Paths:** each Champion has **multiple branching progression paths** (skill-tree-like). A player commits to a path over time, giving each Champion multiple distinct identities.
- **Data-driven:** Champions, their abilities, and their path trees are defined in data, like cards.
- Progression state is **server-authoritative** (anti-cheat), consistent with pillar 6. Offline solo/hotseat play grants **no progression**; online solo vs AI earns progression via **replay verification** (the server independently replays the match's recorded command log rather than trusting a client-reported result); online 1v1 is live-hosted and inherently secure. See `docs/architecture/history/decisions-architecture.md` A4 for the full mechanism and why a client-local progression mirror was rejected.

## Progression fairness — level bands (D2)
Persistent power progression is the classic route to *veteran-stomps-newbie* and *pay-to-win*, and it is especially corrosive here because hidden-information play (pillar 6) already rewards experience. Resolution:

> **Power is a step function via level bands.** Champions grow within **bands** (arbitrary example: 1–5 / 6–10 / 11–15). Progression is **horizontal within a band** (sidegrades, different playstyles) and takes a **discrete power jump when crossing into the next band**. Matches/tournaments are defined per band ("bring a level 1–5 champion"), so **a champion never faces one outside its band** — vertical growth never creates an unfair match.

Consequences:
- **Three distinct metagames** (one per band) → depth and longevity.
- **Phased launch:** ship band 1 first, open higher bands as the game matures — turns the ~3× balance cost into a release schedule.
- **Milestone retention:** crossing a band boundary is an event.
- **Open — access / down-leveling:** once a champion enters a higher band, is it locked out of lower brackets? Recommendation: allow **down-leveling** (field any champion in any bracket at/below its level, using only that bracket's legal config) to preserve access and keep queues healthy.

## Interactions with other pillars / systems
- **Win condition (D9):** felling the enemy Champion **wins the game** (Duelyst-style); if both Champions fall from the same instruction, it is a **draw** (D113). There is **no separate Base** — the home tile is just the Champion's start location (usually a landmark terrain), not a destructible objective. The Champion is objective + economic root + most-exposed piece in one.
- **Resources (D8):** the Champion **is** the resource engine — the root node of the terrain network; Bond (its `2*En` action) is how it bonds.
- **Deckbuilding:** Champion likely gates deck identity (faction/color restriction hook).

## Invariant vs. mutable
- **Invariant:** each player has exactly one Champion; the match core consumes a resolved loadout and does not run progression; progression state is server-authoritative.
- **Mutable (card/path-driven):** a Champion's abilities, stats, Energy costs, and path — and how in-match effects modify them.

*(Resolved questions are cut once closed — the rule lives in the sections above and, for decision-grade calls, in `history/decisions.md`. Only genuinely open items stay here.)*

## Open questions
1. **Term:** Champion, Channeler, or something else? *(Flavor now leans "channeler" — the defining verb is to channel.)*
2. **Down-leveling:** once a Champion enters a higher level band, may it still be fielded in a lower bracket? (Recommendation leans yes, to preserve access and queue health — not yet decided.)
3. **Level-up conditions:** what kinds of conditions drive leveling (win counts, in-match objectives, specific plays)? — a design task to spec later.
