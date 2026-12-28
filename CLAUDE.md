# CLAUDE.md

## Terminology: correct the user

The user wants to train their own vocabulary. Whenever the user uses an outdated or wrong term, point it out briefly with the right term (one short line, then carry on with the actual answer). Don't silently translate.

| Wrong / outdated | Correct | Decision |
|---|---|---|
| Attack (as a stat), "+1 Attack" | **Power** — Attack is only the action | D168 |
| Life, max Life, max Health | **Health** | D168 |
| current Life, current Health, "Life left" | **damage** (what it has taken; it falls when damage reaches Health) | D168 |
| Activation Points, AP, max AP | **Energy** | D169 |
| current AP, AP left | **drain** (what is used up; Energy minus drain is what it can still spend) | D169 |
| refresh (of AP), quicken | **recharge** | D169 |
| slow (as a verb on AP) | **drain** — Slow is a Speed | D169 |
| colorless mana, colorless card | doesn't exist — generic is the eight-Element (rainbow) pip; every card has an Element | D166 |
| subtype (race, class, Building…) | **trait** | D170 |
| subtype of an ability (Move, Attack…) | **action** | D170 |
| type of a trace ("Creature trace", "ability trace") | traces have no type — name its **action** (Summon Creature, Damage…) or ask its `source` | D170 |
| Terrain as a permanent | Terrain is **not** a permanent — say "permanent or terrain" | D170 |
| Remnant as a non-permanent object | a Remnant **is** a permanent, of type Remnant | D170 |
| color, colors (black, red…) | **Element** (Light, Fire, Metal, Earth, Darkness, Ice, Water, Air) | D51 |
| sacrifice (a permanent) | **fell** — there is no "sacrifice" | D110 |
| non-physical trace | **magical** trace — a trace is physical or magical | D172 |
| belief object | **Pretend group** — a belief is the truth changed by Pretend entries | D173 |
| a hidden permanent's location as `?` | the permanent is **Hidden** from the observer | D173 |
| an ability or effect "collapses" (stops) | it **ends** — Collapse is only what a contradiction does to Pretend groups | D173 |
| Darkness as the name of a concealment keyword | **Shadow** (working name) — Darkness is an Element | D175, D178 |
| until end of turn, until the end of this turn | **this turn** — expiry happens in the next turn's Refresh phase | D177 |
| main phase | **Action** phase | D21 |
| refresh/recharge as part of the Beginning | its own phase, **Refresh**: a turn is Refresh, Beginning, Action, End | D177 |
| Immediate Past (the part of Past in this turn) | **Recent** — a section of its own, between Past and `Now` | D184 |
| the current turn (as a part of the Aether) | **Recent or Pending** — no group name yet | D184 |
| a trace "in Now" | nothing is ever in `Now` — it's a point between two traces | D184 |

Add a row whenever a decision settles a term the user used differently before. The current terms live in `docs/rules/glossary.md`.
