# Playtest Variants — Alternatives Worth Trying

*`history/decisions.md` records the **current** rule for each decision — one answer, the one the game
actually runs on. This document is different: it's where we park **alternatives that lost (or
haven't been decided) but are worth keeping on hand** to actually playtest later, with the
reasoning for/against each, so a promising idea doesn't get lost the moment a default is picked.
Promote an entry into `history/decisions.md` the moment it's actually adopted; leave it here otherwise.*

**Status:** Living list · **Date:** 2026-08-09

---

## Champion realm-constraint movement (D9)

**Current rule:** while connected, the Champion may only move onto hexes it has itself bonded,
at `2AP`; `0AP` Collapse Network drops the whole bond set and frees movement. See `../champions.md`.

### Variant 1 — network follows the Champion at a AP premium · SUPERSEDED
The Champion is the network's root; a pricier `2AP` move keeps the network **active** as it
relocates (nothing pauses), while the cheap `1AP` move (same as any creature) lets the network
**collapse** instead — every bonded terrain no longer reachable is reversibly paused, restored
the moment a path reconnects (same mechanic as enemy blocking, just self-inflicted).

**Why replaced:** never actually restricted *where* a disconnecting move could go, so "keep the
network" was rarely worth the 2AP premium in practice.

### Variant 2 — "reachable through" bonded cells, not "is" a bonded cell · SUPERSEDED
The first lock-in draft required the destination to merely be *reachable through* bonded,
enemy-free cells — in practice this meant any hex adjacent to a bonded cell qualified, not just
the bonded cells themselves.

**Why replaced:** a Champion could still drift one hex outside its actual claimed territory while
"staying connected" — playtesting showed this reads as "I can still move outside of the network."
The current rule requires the destination to *be* a bonded cell, full stop.

## Attack and Defend cost (D15, D116)

**Current rule (D116):** Attack `3~AP`, Defend `1~AP` (option O4 below); the **Defender** keyword
gives `1AP: Defend`. See `history/decisions.md` D116 for the full rationale.

### The six options compared (D116)
`x~AP` = spend x, no more abilities this turn; `x!AP` = drain all remaining AP; `0*AP` = free,
once per own-turn cycle. Results per scenario: ✓ desired outcome, – a matter of preference, ✗ fails.

| | Attack | Defend | S1 | S2a | S2b | S2c | S3 |
|---|---|---|---|---|---|---|---|
| **O1** | `3!AP` | `1!AP` | ✗ | ✓ | – | ✗ | ✗ |
| **O2** | `3!AP` | `1~AP` | ✗ | ✓ | – | ✗ | ✓ |
| **O3** | `3~AP` | `1!AP` | ✓ | ✓ | – | ✓ | ✗ |
| **O4** (adopted) | `3~AP` | `1~AP` | ✓ | ✓ | – | ✓ | ✓ |
| **O5** (old rule, D15) | `3!AP` | `0*AP` | ✓ | ✓ | – | ✓ | ✗ |
| **O6** | `3~AP` | `0*AP` | ✓ | ✓ | – | ✓ | ✗ |

- **S1 — mirror trade.** Two creatures (4 AP, Attack 3, Life 5); a attacks b, b defends, then b
  attacks a in its own turn. Desired: a draw (both die) — attacking first must not be worse than
  being attacked. With `!` on Attack the attacker has 0 AP and can't defend: D15's original bug.
- **S2a — reach pays off.** a (5 AP, Attack 3, Life 4) moves 2 and attacks e (Life 3), killing it.
  Desired: the all-in attack is worth it. All pass.
- **S2b — all in, the target survives.** As S2a, but e has Life 5 and attacks back. Under O1–O4 a
  can't defend (it spent everything); under O5/O6 it defends for free. **Both are legitimate
  styles:** O1–O4 reward getting into position first, O5/O6 reward attacking.
- **S2c — step adjacent and wait.** a moves next to e without attacking; e attacks, a defends; then
  a attacks e. Under O1/O2, e has 0 AP after its own attack and dies undefended — whoever attacks
  first loses, so both sides wait (a standoff). The other four give the symmetric trade.
- **S3 — Neutral bait.** An idle creature (4 AP) is attacked by a Neutral monster in Neutral A's
  turn, then by the other Champion's creature. Desired (user's call): it can defend against each
  opponent once — keeping AP back buys one defence per opponent turn; otherwise monsters become a
  tax on defence against the real opponent. Only the `1~AP` options pass.

**More scenarios** (S4–S10, not played through) and the definitions above: `../examples/combat-scenarios.md`.

**Looked for and not found: a standoff under O4.** The closest case is a **fortress** — a hex full of
Defender-keyword creatures, which gang up (D13) on every attack while attacks come one at a time, so
attacking that hex is always bad. Without the keyword, `1~AP` breaks it: defenders are locked after
one defence per turn, so later attacks the same turn land undefended. The user accepts the fortress:
it is unlikely, and setting one up on a hex important enough to need attacking deserves the reward.
**Known O4 cost:** the `~` lock also stops the defender (or attacker) from using its own abilities
for the rest of that turn — e.g. a pump ability after defending.

### Variant 1 — `1!AP` (Exhaust) · REJECTED, concrete bug found
Defending costs `1!AP` (exhaust to 0), at most once per turn, gated on having AP left. **Why it
failed** (the scenario that killed it): two mirrored creatures (5 Life / 3 Power / full AP)
trade blows — attacker attacks (exhausts itself, default `3!AP`), defender defends (exhausts
itself too, `1!AP`), both take 3 damage. Both are now at 0 AP, but AP only refreshes on its own
controller's *own* Beginning phase — the defender's controller acts next, so it refreshes almost
immediately; the attacker's controller doesn't act again for a full round. In that window the
former defender attacks the still-exhausted former attacker for a free, undefended kill. Net
effect: **attacking first is strictly worse than being attacked** — an incentive against
attacking, the opposite of the intended design. Not a balance nitpick, a structural bug in how
the rule interacts with turn-based AP refresh.

### Variant 2 — the "recovery pulse" idea · proposed 2026-08-09, not evaluated or implemented
Instead of decoupling Defend from AP (what `0*AP` does), fix the *refresh timing* that actually
caused Variant 1's bug, and let Defend stay a normal AP-gated action:
- **(a)** Defend (and other actions) go back to being priced with an ordinary AP cost, e.g.
  `1!AP` again — no bespoke rule for Defend specifically.
- **(b)** New general rule: every actor regains **`1AP`** at the **beginning of the opponent's
  turn** too, on top of the existing full refresh on its own Beginning phase — a second, smaller
  refresh pulse every round instead of one big one. This is what closes Variant 1's gap: an
  exhausted attacker isn't stuck at 0 AP for the opponent's *entire* turn, just until that small
  trickle arrives.
- **(c)** New cost flavor, **`x!!AP`** ("double-exhaust"): like `x!AP`, but the actor also
  **skips the opponent's-turn recovery pulse from (b)** — its exhaustion genuinely lasts the
  full round, not just until the next small trickle. Flavor: the action was so costly it doesn't
  even recover for the quick pulse. `!` vs `!!` becomes a real per-card dial: "this drains you
  for a moment" vs. "this drains you for the whole cycle."

**Argued for (the idea's own appeal):** doesn't special-case Defend at all — a creature "can't
defend" as a *consequence* of being out of AP, exactly like every other AP-gated action, matching
MTG's tapped state (tapped means *both* "can't block" *and* "can't activate tap abilities," one
unified state, not two separate rules). Also opens design space elsewhere: any `1!AP`-costed
ability becomes meaningfully riskier once there's a recovery pulse to weigh against it (skip the
pulse via `!!` for a stronger effect, or take the plain `!` and stay defensible sooner).

**Argued against (the idea's own cost):** touches a foundational rule — AP refresh was, until
now, a single well-understood event (your own Beginning phase, full refresh, no partial states).
Adding a second, smaller refresh point makes "how much AP does an actor have right now" depend on
*two* timing rules instead of one, for every actor, every turn — a permanent complexity increase
across the whole engine, not a one-off card effect. Plus a third cost-flavor axis (`!!`, next to
`!`/`*`/`^`) for players and card designers to track.

**Rough sketch only (2026-10-23, from Track A item 57).** Revisit only if the current combat system
shows problems in playtesting. The user's version: Attack `3!AP`, Defend `1!AP`, every creature gets
1 AP in the opponent's turn, and the `~` flavor is dropped. Open concerns:
- **Acting no longer costs defence.** Every creature can defend once per opponent turn, whatever it
  did in its own turn. A creature that attacked (`3!AP`) still defends next turn. Under D116 a
  5-AP creature that moves 2 and attacks can't. In MTG attacking costs blocking, because the attacker
  taps (unless it has vigilance). `!!` restores the cost only on cards that print it.
- **Connected Champion and Companion defence** costs `2~AP` (D134), so 1 AP doesn't cover it.
  Needs its own answer.
- **"+1 AP" tricks lose their surprise.** A creature at 0 AP no longer looks spent in the
  opponent's turn, because it always gets the pulse.
- **Summoning sickness (item 57):** a fresh creature defends through the pulse. A creature flashed
  in during the opponent's turn still needs Haste 1 to defend right away.

**Not adopted.** D116's `3~AP` / `1~AP` fixes the same bug differently: the attacker keeps its leftover
AP for defending, so no second refresh point is needed — at the price of one new cost flavor (`~`).
Variant 2 stays here as a real alternative worth an actual playtest.

---

## How the cost marks are tracked (D176, D183)

**Current rule (D183, adopted to try):** once per turn (`x*En`) and the `~`/`!` lock are
conditions on the traces in the current turn — the ability is activatable while no trace with its
action that you control is there, the permanent while no trace there shows it paying `~` or `!`.
Destroying or moving your own trace frees the action or the permanent. See `../economy.md`.

### Variant — K1, a lock with a duration on the permanent · NOT ADOPTED, the way back

Paying `x*En` adds "this ability can't be activated this turn" to the permanent; `~` and `!` add
"can't activate abilities this turn". Added abilities with their own duration (D182), so no new
mechanism, and trace cards can't free anything. Goes along with Bounce and Flicker, and with a
copy (a copy of a Champion that drew couldn't draw). **Worth revisiting if:** freeing actions
through the Aether turns out too strong, above all extra attacks.

### Variant — K2, a counter on the ability · NOT ADOPTED

The ability counts its uses this turn; Refresh resets it. A new kind of property and a new reset
step; unclear whether the counter survives a Bounce.

### Variant — "a trace of this ability" · NOT ADOPTED

Once per turn keyed on the ability (the trace's source), not its action. Every `*` card has to
say it, and the shared-action design space ("activate exactly one of these") is lost.

---

## Summoning sickness (D89, D160)

**Current rule (D160):** a permanent enters with 2 Activation Points (placeholder, below the Attack
cost), so it can defend and act cheaply but can't attack until its first refresh. See `../economy.md`.

### Variant — full AP, Quick abilities only until the next Beginning · NOT ADOPTED, fallback
A permanent enters with its max AP but can use only Quick abilities until its controller's next
Beginning phase. Defend is Quick, so it can defend, including right away when flashed in during the
opponent's turn. Move and Attack are Slow (D75), so it can't take them. Closest to MTG: a creature
with summoning sickness can block but can't act on its own initiative. **Why not adopted:** it
needs a "sick" status to track and show, and every Quick ability works at full AP right away. Haste
would mean "may use Slow abilities right away". Keep it in case the combat system shows problems.

---

## Structure control (D24)

**Current rule:** dynamic — a Structure is funded/controlled by whoever *currently* bonds the
terrain cell it sits on, tracking bond changes live, exactly mirroring Terrain's own rule (funding
can be a Companion; the strict controller is that Companion's own Champion, D28). See
`history/decisions.md` D24.

### Variant — fixed at build time · REJECTED in favor of dynamic
Whoever bonded the terrain when the Structure was cast keeps control permanently, even if that
bond later breaks or the cell gets re-bonded by someone else — Structures behave like Creatures,
owned for life once built.

**Argued for:** avoids a real board consequence the dynamic rule introduces — re-bonding
contested or newly-unbonded terrain (e.g. after the Companion that bonded it dies) lets the
opposing root **capture an enemy Structure positionally, without ever attacking it**. A player who
built a Structure might reasonably expect to keep it regardless of what happens to the ground
under it later.

**Argued against (why dynamic won):** fixed-at-build-time is a special case — every other
non-actor permanent (Terrain) already has control track the current bonder live; carving out an
exception for Structure just because it happens to sit on top of one breaks that symmetry for no
new capability. The "capture via re-bond" consequence isn't a bug either — it fits D8's existing
"denial is positional and reversible" shape and gives Structures a distinct vulnerability from
creatures (starve the land under it, don't fight it), which reads as a feature once framed that
way.

**Worth revisiting if:** playtesting finds Structure-capture-via-re-bond feels too strong (a
"free" removal with no combat, no cost) or too situational to matter (contested terrain rarely
gets fought over enough for this to come up) — either direction could argue for reverting to
fixed control.

---

## Creature/permanent location model (D31–D34)

**Current rule:** every spatial permanent's location is uniformly (terrain, layer); "vehicle" and
"transport" flavor (e.g. a Helicopter Item) is achieved through ordinary ability-granting
(Flying, cost changes) on the carrier, never by moving a creature off the board into a container.
See `history/decisions.md` D32.

### Variant — true containment ("inside" a Vehicle/Structure) · REJECTED, not built
A permanent could have a third kind of location beyond (terrain, layer): "inside" another
permanent (a Vehicle, or a Structure hiding a creature within it), removing it from the hex grid
entirely — with its own embark/disembark actions, capacity limits, visibility rules, and rules
for what happens to the contents if the container dies.

**Argued for:** more realistic for genuine transport/ambush flavor — a creature loaded into a
Vehicle would be fully off-grid and untargetable until it disembarks, and a container's death
could threaten its cargo, which ability-granting alone can't express.

**Argued against (why rejected):** doubles the location model for a flavor payoff most cards
don't need — a full containment system needs its own capacity, visibility, and
embark/disembark cost rules, all new surface area. Everything asked for so far (a Cannon
granting Ranged Attack, a Helicopter granting Flying + speed, "hidden in a building") is already
covered by the existing Item-grants-ability pattern plus Below-layer concealment (D31) — no
card yet needs a creature to actually leave the grid.

**Worth revisiting if:** a future card wants a creature to be genuinely untargetable/off-grid
while "loaded," or wants container-death-destroys-cargo — that's the point where ability-granting
stops being enough and true containment earns its complexity.

---

## Item Life (D34)

**Current rule:** an Item has no Life at all — never a combat participant, removed from play only
via an explicit printed effect (destroy/sacrifice), never by combat or splash damage. See
`history/decisions.md` D34.

### Variant — Item has Life, destroyable by damage · REJECTED
Give Item a Life total like Structure, so generic damage/AoE effects could destroy a loose item
lying on a hex (e.g. a Spell that burns everything on a cell).

**Argued for:** more uniform with Structure (which does have Life); opens a design space where
area-damage effects also threaten loose equipment, not just creatures.

**Argued against (why rejected):** Structure's Life exists specifically because it's a combat
participant (attackable, D24) — an Item never is, so a Life total would only ever matter for a
niche AoE-destroys-loose-items interaction nobody has asked for. Simpler and more legible to keep
Item removal strictly card-driven ("destroy target Item" as a printed effect) than to give every
Item a hidden Life stat on the chance a future card wants to burn the ground.

**Worth revisiting if:** a real card idea wants area-damage to sweep loose items off a contested
hex as a genuine tactical option.

---

## Objects leaving every zone (D97)

**Current rule (adopted to try):** an object that leaves every zone ceases to exist; links through
it are joined up. A permanent's trace lasts as long as the permanent (D182), so a permanent stays
reachable through it. See `../object-properties.md` §2.

### Variant — record state · NOT ADOPTED, kept as the fallback
An object that leaves every zone stays as a record: no player can select it, but stored links
(`source`) still reach it, so a permanent stays reachable through its long-faded trace.

**Argued for:** nothing is ever lost; any chain can always be walked back to its card.

**Why not (for now):** it is an exile zone under another name. (It was also argued to remove D97's
age-hardening; D182 dropped that.)

**Worth revisiting if:** cards keep wanting to reach a faded trace. Switching back only changes what the rules may read; the engine can keep the records anyway.

## What a falling permanent leaves (D110, D111)

**Current rule:** a permanent that falls ceases to exist. A fallen Creature or Companion leaves a new
Remnant on its terrain; a fallen Structure leaves nothing. See `../object-properties.md` §5.

### Variant — Grave/Ruin as a status of the same object (D88) · REVERSED by D110
A dead creature stays the same object, with its own card, in a Grave status.

**Argued for:** references survive death. A trace that kills its target can still read it
afterwards: "destroy T, then create a Warrior within distance 1 of T" works, since the Grave keeps
T's location.

**Why replaced:** death becomes a special case next to Flicker and Bounce. Every Ancestry cascade
had to say "dies or leaves the Island", "target creature" needed a rule to exclude Graves, and
returning a Grave needed its own "reverse the status" rule. As new objects, all three fall out of
existing rules. The lost references are handled by targeting the hex.

**Worth revisiting if:** "do something where it fell" cards turn out frequent and the hex-target
wording reads badly in practice. The other way out is last-known information (MTG 608.2h) — also
rejected for now, since it is a new mechanism and would change Flicker too.

### Variant — every fallen Structure leaves a Ruin (D40, D88, D110) · DROPPED by D111
A fallen Structure leaves a Ruin in its slot: an Object that occupies the slot until a Structure is
cast onto it (replacing it in one action) or an effect clears it. Cards can require or consume
Ruins, and raise rebuilds the Structure.

**Argued for:** symmetry with the Remnant; a battlefield that shows its history; a resource for
"build on a Ruin" cards.

**Why dropped:** no card wanted a Ruin for its own sake. The only named use was "cheaper built on a
Ruin" (a cost reduction, outside the prototype scope); the only prototype card, Watchtower ("can
only target a terrain you control with a Ruin"), existed only because Ruins existed. Yet Ruins cost
a type, a slot rule, and a Structure case for raise — and a leftover every Structure produces by
default, with no reason to stay around, is a generous default (D14). Now a Structure that should
leave a ruin creates one itself with a fall trigger ("When this falls, create Ruined Tower on its
slot"), and the ruin is an ordinary Structure with its own abilities.

**Worth revisiting if:** many Structure cards end up printing the same "leave a ruin" trigger, or
"build on a ruin" turns out to be a strong design space — then a default may pay for itself.

---

## Combat procedure (D117, D171)

**Current rule:** Attacks activated while your Attack trace is the only thing in Pending merge into
it, one fight per attacker, also against different targets (D171). Defend is a Quick activated
ability against a target attacking permanent; its trace adds the creature to that attacker's fight;
defenders accumulate bit by bit; each fight checks at resolution whether it is still defended, and
all fights resolve as one instruction. See `../interaction-stack.md` §Combat integration.
**Playtest points:** defending bit by bit lets the defender always answer last with another body —
watch whether combat tilts too far toward the defender (with gang-up, D13). Merged attacks show the
defender every attacker before it commits — watch whether players ever merge, or always attack one
at a time.

### Variant — a trace closes once its controller passes · NOT ADOPTED, the fix if needed
A trace accepts merges only until its controller first passes priority, so attackers are fixed
before any defender is declared (declare attackers, then defenders). Dropped because the attacker
could attack again right after the resolution anyway, the defender can still defend a late attacker,
and attacking bit by bit offsets the defender's last word (D117). **Adopt if** joining after
defenders are known turns out too strong.

### Variant — attack merging only through a keyword · NOT ADOPTED, worth a playtest
Attacks never merge by default; a keyword grants it, e.g. **Pack**: "`3~En`, Quick: this creature
joins target attacking creature's Attack trace, attacking the same target; it has +1 Power while
another creature is attacking." Pessimistic default, and merging shows up only where a card makes
it pay off. **Against (why not adopted):** the base rules cost the same — fights in one trace, Defend
on an attacking permanent, fights resolved as one instruction — the keyword only gates who may
merge; and one mechanism for all physical actions was preferred, leaving room for synergies not yet
seen (a Quick spell boosting every attacking creature). Revisit if merged attacks turn out to be
either never used or too strong.

### Variant — combat phase · NOT ADOPTED, worth a playtest
Action → Combat → Action, the combat phase a sequence of steps with priority windows (declare
attackers → window → declare defenders → window → damage), like the Beginning phase. **For:**
several attackers on one hex and "who defends whom", decisions made with every attack visible,
fewer interruptions (two windows and one defender step per combat), a clear combat moment for card
text and the GUI. Never rejected in the records — only postponed as "simpler for now" (D3, D21).
**Against:** loses interleaving (attack, free a hex, move through it), puts priority windows outside
the Aether, and makes Attack not a trace while Move still is. D171 gives several attackers on one
hex and "who defends whom" inside the Aether, with interleaving kept; what it doesn't give is a
single declare-defenders step.

### Variant — Defend counters Attack · NOT ADOPTED
The user's option: the Attack creates a rule-made, Instant "declare defenders" trace; declaring
defenders creates a Defend trace, whose resolution runs the fight and removes the Attack trace, like
a counterspell; an Attack that still resolves is undefended. Uses the Aether as intended, but needs
rule-made traces, a trace removing another trace, and several Physical Traces in Pending — three
mechanisms the adopted rule doesn't need.

### Variant — physical actions outside the Aether · REJECTED
Each physical action a fixed step sequence with priority windows (Attack: declare → window →
defenders → window → damage), nothing physical in Pending, Quick redefined as "during a physical
action's window". Keeps interleaving, but the defender is prompted once per attack. Rejected by the
user: one more area to keep track of, next to Matter, own Mind and Aether — and it should be
solvable with the Aether.

### Rejected — a two-stage Attack trace
The Attack trace survives one round of passing priority, defenders are declared, then it resolves
after the second. Gives both windows, but is a special rule for Attack traces — exactly what the
user ruled out ("use the Aether as intended or not at all").

## Ranged attacks (D127)

**Current rule:** `Ranged a-b` reaches distances a to b (Melee: 0–1); a creature may Defend only if
the attacker is within its own attack reach (distance only); every defender hits back. The attack
target keeps its Slice. **Playtest point:** the user isn't sure this is intuitive — in particular a
melee defender that can't step in against an archer 2 hexes away, and a Ground archer that hurts a
flyer only by defending.

### Variant — defendable, no retaliation (guess G7) · NOT ADOPTED
Anyone eligible may defend a Ranged attack and absorb it, but nobody hits back. Kept one combat
procedure, but needed Ranged as an exception to universal retaliation.

### Variant — undefendable · NOT ADOPTED
A Ranged attack hits its target directly. A sniper keyword: picks off pieces behind a wall of
defenders, and would want a specific target creature instead of terrain + Slice + entity.

### Variant — "the defender could attack the attacker" · REJECTED
The user's first formulation. Read literally it also checks Slices and "can't attack": Ground
creatures could no longer defend against a diving flyer (Ground can't attack Sky), and a creature
with "can't attack" could never defend — both unwanted. Narrowed to distance only.

### Variant — no Slice in the attack target · REJECTED
Claude: an attack names terrain + entity; a flyer's attack reaches Ground and Sky, the damage split
among both. Removes the one Slice choice, but a flyer could no longer fight enemy flyers only —
Ground creatures could always step in.

### Variant — derive the Slice, "Sky first" · NOT ADOPTED
A flyer attacks the Sky while the enemy has a flyer on that hex, and dives only once the air is
clear. No choice at all, but an extra rule, and no diving past enemy flyers. Kept the rare Slice
choice instead.

## What a raised Remnant brings back (D110)

**Current rule:** a Remnant keeps only the fallen permanent's name; raise builds the permanent from
the printed card, so a permanent change (e.g. a raised max-Life) is lost at the fall. False values
(a Mimic face) end at the fall too — Mimic should state that its face collapses then.

### Variant — the Remnant keeps the true changes · NOT ADOPTED (playtest)
The user's preference: the Remnant carries the fallen permanent's last true values as properties
irrelevant to the Remnant itself, read only by raise, so a raised creature keeps its permanent
changes. Claude against: death should feel like a loss, and killing a buffed creature would be a
weaker answer whenever a raise is around. Kept the printed card as the playtest version; the
scenarios that test it are `PLAN.md` Track C item 13.

## What a contradiction reveals (D146, D164, D165, D173)

**Current rule (D165, D173):** an observation — the certain properties and the damage a creature takes —
that contradicts an observer's view destroys, for that observer, Pretend groups: its Pretend entries
newest first, skipping those on properties the instruction didn't read (its checks included), one group
at a time until the observation fits. A destroyed group is revealed whole, its source's trace included
while that still exists. Hidden is never destroyed; for cards, a `?` stays `?`. The first three variants
below differ from it only in what is observed.

### Variant — destroy on read (the base solution) · NOT ADOPTED (playtest)
A lie goes as soon as an instruction reads a false value, whatever is observed; rule steps never
reveal. False values then never spread: no derived belief objects, no replay. Weak spots a
playtest must show: paying AP reads AP although "enough AP?" has the same answer both ways, so a
face with a different max AP goes at the creature's first action; a read the player doesn't
observe (a fight in darkness) would reveal to it as well. It still needs a contradicted certain
observation to reveal too (a trace still in the Aether that its version has already ended).

### Variant — "changing": damage and Health observed whenever damage changes · NOT ADOPTED (playtest)
Adds a creature's damage and Health (D168) to the observation list whenever its damage changes.
Return damage on a Mimic whose Health is false then reveals it, even when it takes the same damage
both ways.

### Variant — certain properties only · NOT ADOPTED (playtest)
D164's observation list, with the whole belief object destroyed: damage taken isn't observed, so a
hit both sides expect the target to survive reveals nothing, and the lie spreads into the target's
Life as a derived belief object.

### Variant — partial reveal (D164) · REPLACED by D165
A contradiction made only the values the instruction read true, with their max values; the cause
and a Mimic's face stayed. Under D165 it exists only as card design, one Pretend per property.
Dropped as a rule because the lie that stays keeps running: a curse fading in a copy that has
already seen the creature's true Power makes the belief false again, and false values pile up
with nothing to clean them.

### Variant — large reveal (D151) · REPLACED by D165
The contradiction also reveals what caused the false value — the traces and their cards (a
modifier remembers its trace) and the static abilities that contribute to it, traced back on the
true state — and corrects later false beliefs from the same cause. D165 brings it back in another
form: the lie is a belief object, destroyed whole with everything resting on it, without tracing
causes on the true state. D151's history rewrite comes back the same way (§History after a contradiction).

### Variant — observe in every combat · NOT ADOPTED (playtest)
Every combat observes the read values of both creatures, whether or not anything contradicts.
Simpler to explain; one fight ends every hidden combat effect on both creatures. The user keeps
it open if contradiction-only plays strangely.

### Variant — static abilities attached to the trace · NOT ADOPTED (idea, user)
A trace carries the static abilities relevant to its action: an Attack trace carries the
attacker's Ranged, a move carries Flying. One general mechanism — the relevant abilities are part
of the trace — instead of a question of what a contradiction observes; which abilities go on which
trace is the same question as which abilities a check reads. Needs tweaking: a trace's content is
copied from each copy's own belief of the ability (D140), so an attached ability would teach
nothing unless it is true in every copy — and then every use shows it, before anyone responds, not
only a contradiction (stronger than observing in every combat). The user finds it interesting;
D165 keeps "a contradiction destroys the lies behind what the checks read" for now.

### Variant — explicit reveal · FALLBACK
No comparison: an instruction always reveals the values it reads (combat reveals the Attack of
each creature that dealt damage), consistent or not — fully explicit, no check after the
instruction, but every instruction must state what it reveals (the old reveal points, D146).
Ends bluffs that were never tested (a curse hit by damage both sides expected to be lethal).
Fall back to it only if the comparison proves unworkable.

### Variant — a contradiction also fills in unknowns · NOT ADOPTED (playtest)
Every value the instruction read becomes true, `?` included. A ranged creature in darkness whose
Attack bluff is caught then also shows its location, because the range check read it — the bluff
on one property exposes another that terrain hid honestly. Try this variant if caught bluffs feel
too toothless.

### Rejected — fit without observing anything (D164)
A certain observation overwrites only what it observes, and every other belief must still be
made to fit. Each way of making it fit was tried and dropped:
- **`?` for every value the instruction read:** the `?` spreads — damage dealt with a `?` Attack
  makes the target's Life `?`, a death check can't run on `?` Life — and the view fills with
  unknowns.
- **The smallest change that makes the belief fit** (a creature that lives gets Life 1): needs a
  choice when several values could be the cause (the attacker's Attack or the defender's Life).
  Tie-breaks tried: enemy values before your own, then a fixed order of (property, controller)
  pairs by how easy each is to pretend; values an opponent's trace touched, most recent first —
  but a Pretend can lie about the property and the target it names, so the trace's claim is only
  a guess. For a location the smallest change is unclear; "keep where its last move put it" is
  `PLAN.md` Track D item 77.
- **The player picks the new values at every contradiction**, with an automatic rule for the
  neutral seats: every contradiction stops the game, and the neutral seats still need one of the
  rules above.
- **Reasoning over every legal trace** to find the cause: a deduction engine (D18), and it needs
  the opponent's hidden cards.

### Rejected — two lies on one value: the value becomes true (D165)
When one of two lies on one value is destroyed, the value becomes true, though the other lie still
explains part of the gap. Simple, and it errs toward the truth; the user wants the other lie to
stay active (D hit by two bluffing creatures: B believes 4 after one is revealed, not the true 3).

### Rejected — two lies on one value: merge at a cap (D165)
Each lie keeps its own difference on the value; a cap that bites partly (a heal on D that the max
cuts short) merges the differences into one resting on both lies, and destroying either makes the
value true. No replay, but one too low in that case.

### Rejected — how the engine holds beliefs (D165)
- **Offsets from the truth** (the engine before D165): break at every cap, so a heal to max needs
  a hand-written patch, and can't hold a creature that fell in one belief only.
- **Five full copies of the state:** one code path, but every trace and rule step runs five times,
  with a death check, ghosts and all in every copy.
- **A list of changes for every value, recomputed on every read:** exact, but too much computation
  over a long game; D165 keeps such a list only where two or more lies meet on one value.

### Variant — an area effect shows its caster what it hit (D173) · NOT ADOPTED, possible Element identity
A spell into a Root the caster can't see ("1 damage to each creature in the Root of h4 and its
neighbors") would show its caster the damage it dealt and what fell, and so where. Under D173 the
caster's view changes nothing for a permanent Hidden from it. As a default it makes every area
spell a scouting tool and weakens the Root; as one Element's strength (reducing uncertainty, D173 B5)
it may be worth a card.

### Variant — the reveal stops at the other Champion's object (S2, D173) · NOT ADOPTED
D173's first version: the traceback followed sources and stopped, destroying nothing more, at an
object controlled by another Champion than the one it started from. B secretly turns A's creature Z's
"gain 3 Health" into no effect; A's Y falls where A expected it to live. A learns Z's true ability, but
B's trace stays secret: "something changed Z". The adopted rule reveals the whole group, B's trace
included (S1). The fix if catching one lie reveals too much.

### Variant — a missed deletion keeps the permanent as a ghost (V4a, D173) · NOT ADOPTED
A permanent deleted while Hidden from an observer stays in that observer's belief, carried by its
Pretends, until the observer observes its absence. Not needed while a Hidden permanent isn't shown:
the adopted rule deletes it in every view. The fix if counts over unobserved permanents ("X = the
number of creatures your opponent controls") come into scope (`PLAN.md` Track D item 106).

### Variant — unknown trace parts become known when observed (`PLAN.md` Track A item 99) · NOT ADOPTED (playtest S23)
A trace carries Pretend entries for the parts an observer doesn't observe (an unknown target, an
unknown source); the version to start with decides them once, when the trace is created. In this
variant an unknown part becomes known as soon as the observer observes it: a target that steps out of
darkness while the trace waits is shown, and the observer can respond to it. A known part never
becomes unknown again; entries are only removed. Following observation both ways fails: a target
seen at creation and Hidden later would be forgotten. Test: `PLAN.md` Track B item 26, S23.

### Variant — Defend targets a fight (D175) · NOT ADOPTED
"Defend against target fight" instead of "target attacking permanent": a fight is a part of the Attack
trace, observed through the attacked Slice, so a defender can Defend against an attacker it doesn't
see. The reach check moves to resolution, against the true state; out of reach, the Defend fails and
its Energy stays spent. Several hidden attackers show as "unknown one, two, three", and the defender
picks one blindly. The user liked that choice among shadow attackers coming at you; the adopted rule
(a melee attacker is seen while it attacks) is simpler. Worth revisiting if hidden melee attackers
should stay hidden in combat.

### Variant — a trace names its hidden actor (H1, D175) · NOT ADOPTED
The trace's `source` as a certain property: B sees "Z hit Y for 3" without seeing where Z is. A
Mimic'd sniper's damage could then contradict its face. The adopted rule hides a hidden source:
decoding an invisible source should be hard.

## Observation (D152, D164)

**Current rule:** one global observation default, overridden by effects for a terrain or a
permanent; a fixed list of certain properties; everything else deduced (D164).

### Variant — observation as abilities of the terrain (D152) · NOT ADOPTED
Every terrain carries one observation ability per Slice (Ground and Sky: everyone; Root: the
permanent's controller, or anyone with a permanent in the Root of this terrain or a neighbouring
one), checked after every instruction. Darkness replaces the ability, found by its action. Every
observation rule then sits on an object, as abilities do — but every terrain carries the same
three abilities, and a global default overridable like any rule does the same job. A simplification
was parked with it: an observation range per Slice as an ability parameter, Darkness setting it
to 0.

### Rejected — your own permanents are true in your copy (D155)
A change to a permanent you control was true in your copy unless a Pretend said otherwise; the
controller saw the true damage, whatever it believed about the source. Replaced by "everything
not certain is deduced" (D164): one model for every object, and a pretended enemy Attack shows
its pretended damage on your own creature.

### Rejected — Life certain for your own permanents (D164)
Your creature's Life would be certain in your copy, so you always see the damage it really took.
Kills every hidden curse on your own creatures: the first hit shows the true Life.

### Rejected — the other variants of `PLAN.md` Track A item 72 (D164)
- **A section as a set of possibilities** ("4–5 cards"): advertises a secret draw.
- **Face-down activation as the default:** the opponent observes a trace's existence, section,
  position and controller, its content `?`. Deception for free without a Pretend, but every
  activation a mystery by default.
- **Rule steps applied from the true state to every copy** (the death check, the AP refresh, the
  pool reset): adopted instead, each copy runs them on its own values, so every false belief comes
  from a tampered trace and everything not certain is deduced the same way.
- **On a contradiction, fitting with the death known:** the fall is shown, nothing else changes;
  superseded by observing the read values.

## Neutral beliefs (D162)

**Current rule:** each neutral seat (Neutral A, Neutral B) holds its own belief copy, updated by
the same rules as a Champion's; a Neutral permanent reads its seat's copy. A Pretend reaches both
seats. Nobody sees a seat's copy.

### Variant — a seat reads its Champion's belief · NOT ADOPTED (playtest)
Neutral A's permanents read Champion A's copy, Neutral B's read B's; no extra copies. A predicts
its seat's monsters exactly, B learns about A's belief by watching them, and B's Pretends fool A's
monsters along with A. The seat a monster is put on becomes a strong choice. Needs a monster to
read its own values as true, since A doesn't observe a Neutral-A monster in the Root. Rejected:
it makes Neutral permanents half-allies of a Champion, not independent (D82).

### Variant — a seat reads and contributes to its Champion's belief · NOT ADOPTED (playtest)
As above, and Champion A also observes through its seat's permanents (Root observation counts
them), so Neutral A's monsters are scouts for A. Rejected for the same reason, more strongly.

### Variant — Neutral reads the true values · NOT ADOPTED (playtest)
No copy: a Neutral permanent observes through the terrain abilities, computed on the true state,
and reads every value as true. Monsters can't be bluffed. Each monster then reveals the truth to
both players by how it acts (a "flee from Power ≥5" monster that ignores a Mimic dragon). The
baseline to compare D162 against.

### Rejected — a copy per Neutral permanent
Every Neutral permanent holds its own copy: the cleanest independence, but an Element that creates
many Neutral permanents makes the number of copies infeasible.

## History after a contradiction (D163, D164, D165)

**Current rule (D165):** each copy's history holds the instructions as that copy carried them out.
An entry produced by a lie ("X got +1 Attack" from a Pretend) rests on the lie's belief object,
displayed or not, and is deduced again when it is destroyed ("+0"); `?` entries stay `?`. So a
later history condition never reads a lie the observer has already seen through.

### Variant — the history is never rewritten (D163, D164) · REPLACED by D165
A contradiction never rewrote the history, since D164 revealed no cause. A later history condition
could then mispredict in a copy whose observer already knew the truth (the same card cast twice in
a row contradicts twice). D151 had rewritten it as part of the large reveal; D165 brings that back
as part of destroying a belief object.


## Splitting a card into traces (D95, D142)

**Current rule:** casting a card creates one trace, holding its whole effect in the normal form
(targets plus a sequence of instructions, `../effect-form.md`).

### Variant — one trace per "then" part · NOT ADOPTED (idea, user)
From the user's early notes (filed 2026-11-08): after a card is cast, each part of its text
separated by "then" goes into the Aether as its own trace. Not discussed further.


## Ordering ongoing effects (`PLAN.md` Track A item 125)

**Current rule (D182):** every object starts from its base values (all its stored properties; a
one-time effect changes them for good); every lasting effect has a trace; for each trace from left
to right in the Aether, every object is updated with that trace. A permanent's trace lasts as long
as the permanent; a granted lasting effect sits at the granting trace; cards in the Mind have no
lasting effects (they create a trace with a trigger). Test scenarios used
to compare the first options: S1 undo a resolved +3 Power with one card; S2 one answer undoes a
spell's +1 on five creatures; S3 destroying a Banner ends its bonus; S4 removing printed and
granted First Strike; S5 Ice, Fire and Light reach a −2 Power curse; S6 a permanent +1 can be
removed later (nice, not required).

### Variant — timed effects with their own expiry · ADOPTED (D182, as an added ability with its own duration)
"Gets +3 Power this turn" ends in the next Refresh whatever happens to its trace (the user's
first reading: in most games the tie to a trace isn't implied, and it should be stated). Can't be
dispelled after it resolves; Ice and Fire can't touch it. Kept as a playtest question against tied
effects ("As long as this is in Past, …"), which need no cleanup trace and stay reachable.

### Variant — abilities only · NOT ADOPTED
Every effect is written onto the permanent as an ability, temporary ones with their own expiry;
"destroy target ability" reaches printed and granted ones alike. Fails S2 (nothing ties one
spell's effects together) and S5 (out of the Aether's reach).

### Variant — granted abilities keep their trace as source · NOT ADOPTED
Written on the permanent, with the trace as `source`: destroy the ability for one permanent, the
trace for all. Met all of S1–S6, but gave every effect two handles; replaced by the split
between added (part of the object) and granted (lasts while the granting object exists).

### Variant — gains as timestamped entries · NOT ADOPTED
Each one-time change kept as an entry in time order (like Pretend entries, D173), so a gained +1
could be removed later. Dropped: a one-time write is the object's single truth.

### Variant — timestamps plus a dependency rule (L1) · FALLBACK
Time order, except that an effect which changes whether another effect exists, what it applies
to, or what its condition reads is applied first; in a loop, time order decides; each effect
applies once (MTG's rule 613.8 inside a layer, a worklist). In the Aether form "leftmost" replaces
"oldest" (I5-b). The fallback if pure left to right feels wrong, e.g. Sky Banner ("Allies with
Flying get +1 Power") left of Wind Shrine ("Allies have Flying") gives a flyer no bonus.

### Variant — timestamps only (L2) · NOT ADOPTED
Gets dependencies wrong: a later ongoing control change leaves a Banner's new ally without its
bonus; a later "Banner has no abilities" leaves the bonus in place; "creatures with Power 3 or
more get +1" ignores an earlier-applied bonus.

### Variant — conditions read stored values (L3) · NOT ADOPTED
Order-free, but a creature showing Power 3 counts as 2 for a condition; the user wants every
condition to read the current value.

### Variant — ongoing conditions don't read Power, Health or Energy (L4) · NOT ADOPTED
A design rule; conditions on numbers only on triggers and one-time effects.

### Variant — two tiers, Hearthstone style (L5) · NOT ADOPTED
Stored entries first in time order, then effects of permanents in timestamp order. Permanents'
effects always beat stored sets; a two-level order by kind.

### Variant — fixed pipeline with restrictions (L6) · NOT ADOPTED
Stored values, then abilities (losing beats having), then ± on numbers, with no order inside a
step. Needs: R1 permanents never set numbers or control; R2 an ongoing removal reaches only
keywords, never another permanent's static ability; R3 ongoing conditions don't read numbers
permanents change; R4 a grant's scope doesn't read granted abilities. Behavior, wanted as an
ongoing set, broke R1.

### Variant — MTG's order: sets first, then ± · REPLACED by left to right
Briefly agreed for permanents with timestamps among them. A history-free rule loses two of four
cases either way (A +1 area, B Power 0 area, a 2-Power creature: "set first" gives 1 even when B
arrives after A; "set last, set is absolute" gives 0 even when A arrives after B); timestamps get
all four right but depend on unseen history once both were there before the creature. Left to
right keeps the timestamp results and makes the order visible.

### Variant — no ongoing sets (R1) · NOT ADOPTED
Sets stay allowed, but are meant to be rare; prefer ±.

### Variant — setters as triggers · NOT ADOPTED
A card that shouldn't be a lasting set lowers and raises the value with triggers instead. Delta pattern: *"Silencing Tower. Structure. When this enters, and whenever a creature comes within distance 2 of this: if that creature doesn't have Silenced, it gets −X Power, where X is its Power, and gains Silenced X: 'When this is no longer within distance 2 of any Silencing Tower, it gets +X Power and loses Silenced X.'"* — keeps gains made inside, needs stored values below 0; its triggers leave a window in Pending. Set-only values only allow snapshot and restore (a Behavior bell): a change made inside is lost, and different setters overlapping restore the wrong value — not worth it for Behavior.
Not needed under D182: a permanent with "creatures within distance 2 have Power 0" works as a lasting
set. The only gain is that one-time changes stay visible under it; and X includes lasting bonuses
read when the trigger resolves, so a lord that leaves in between is given back by "+X".

### Variant — every "this turn" effect tied to a trace · NOT ADOPTED
Would follow from "modifiers live only in traces" taken strictly. Timed effects are wanted (user);
as an ability added to the permanent with its own duration they need no rule of their own (D182).

### Variant — a granted lasting effect at the receiving permanent's trace (G4-b) · NOT ADOPTED
A trace gives a creature "allies get +1 Power"; the +1 would sit at the creature's trace. If that
trace is left of "creatures lose all abilities" and the granting trace right of it, the +1 applies
before the ability exists in the sweep.

### Variant — two sweeps (G4-c) · NOT ADOPTED
A first sweep adds abilities to objects, a second applies modifiers. MTG's layers 6 and 7 — an
order by kind — and it loops when a grant's condition reads Power.

### Variant — no granted lasting effects (G4-d) · NOT ADOPTED
Simple, but loses the classic aura ("this creature gives allies +1 Power" granted by a spell).

### Variant — lasting effects of cards in the Mind at the trace that moved the card · NOT ADOPTED
An Anger-style card's effect sits at the trace that put it into its section (Setup, a draw, a
cast), and that trace lasts while the card stays there. Destroying the trace then: destroys the
card (M4-a) — destroying Anger's cast trace would wipe the creature, the trace and the card in the
Discard, too strong; only ends the effect (M4-b) — needs a stored "inactive" state; returns the card
(M4-c) — odd for a draw, impossible for Setup. Also **A1**: at that trace while it exists, then
leftmost; **A2**: always leftmost with the Setup traces; **A3**: a card moved by a cost isn't bound to
the trace. Replaced by triggers that create a trace (D182).

### Variant — a lasting copy as a set at its trace (CP-a) · NOT ADOPTED
No new rule, but a copy is nearly always cast after the lords, so it wipes their bonuses: the copy
shows 2 while the original shows 3. Also **CP-b**: a lasting copy replaces the values the sweep
starts from, so every lasting effect still applies — an exception to the one order, like MTG's
layer 1. And **copying the original's values at the copy trace** (C1-b) instead of its base
values: counts lasting effects twice. Copy stays one-time (D182).

### Variant — control only as a one-time change · NOT ADOPTED
A temporary steal as a give-back trace: "Afterwards, the player who controlled it when this was
cast regains control. Countdown 1" (needs item 102; naming the player at casting keeps overlapping
steals right). Under D182 a lasting control change ends with its trace; overlapping steals go by
order.

### Variant — Behavior deleted on a change of control, or "player" while controlled · NOT ADOPTED
Every effect that returns a permanent to Neutral (the end of a temporary steal) would have to name a
Behavior again. Kept instead, without effect while a player controls the permanent (D182).

### Variant — Element as a changeable set (E2) · NOT ADOPTED
Effects add or remove Elements like traits (the Corruption idea's Taint). Needs a rule for what an
Element on a permanent does; Element stays derived (E1) until a card needs it.

### Variant — only permanents with a lasting effect keep their trace (P3) · NOT ADOPTED
A vanilla creature's trace fades with its Duration, which keeps Past small. A creature whose trace
has faded and that later gains a lasting ability has no place in the order.

### Variant — aging: a permanent's trace reachable only during its Duration (O2) · NOT ADOPTED
Keeps D97's age-hardening as a rule; the trace stays for the order but cards stop reaching it. Also
**the Aether fog** (user): faded traces of permanents go into a fog where nothing reaches them but
they keep their order. The order must stay visible (Banner and War Drum give a 2-Power creature 4
or 3 depending on it), and then the fog is just traces in Past nobody can reach. A card that wants
aging says so.

## Countdown and the Aether's order (D179)

**Current rule (D179):** Countdown goes down by 1 in each Champion's Refresh; at 0 the trace enters
Pending and resolves in that turn's Beginning, after the start-of-turn triggers; an effect that
brings it to 0 sends it to Pending at once. Future is sorted by Countdown; only `Now` moves; a new
trace without Countdown enters next to `Now`; an effect that moves a trace or changes its Countdown
lets that effect's player place it — anywhere in Past or Pending, or among equal Countdowns.
Duration counts from the trace entering Past and starts over on each entry.

### Variant — Countdown counts like Duration (101-a-2) · NOT ADOPTED (playtest fallback)
One counting rule for both (the current turn, then player turns). Countdowns would mostly resolve
at the start of Neutral turns: "Add 3 mana. Countdown 2" cast in A's turn arrives in Neutral B's
turn and is emptied in A's Refresh. Kept as the fallback if two counting rules feel wrong in play.

### Variant — Duration counts like Countdown (101-a-3) · NOT ADOPTED
Duration 1 would last through the following Neutral turn; D177 rejected that (a creature that
attacked with `3~En` couldn't defend against Neutral A's attacks, D116).

### Variant — a Countdown at 0 waits for the next player Beginning (Z2) · NOT ADOPTED
Every countdown resolves at the same kind of moment; paying off or speeding up then only picks
which player turn. Also **Z3**: Z2 by default, and a card that wants "now" says so. Rejected: a
trace waiting at 0 in Future is a strange state, and Pending already handles mid-turn entry.

### Variant — Future ordered by entry (54-b) · NOT ADOPTED
A trace keeps the position where it entered, whatever its Countdown. Stable, but the picture no
longer shows what resolves next, and the number and the position can disagree.

### Variant — new traces anywhere among the Countdown 0 traces (P2) · NOT ADOPTED
One placement rule for everything, chosen by the trace's controller. Adds no power — placing a
trace deeper is the same as passing and casting it after the other resolves — and puts a placement
decision on every cast and every Neutral Behavior.

### Variant — the trace's controller places it · NOT ADOPTED
Instead of the player whose effect changes the Countdown. Delay on an opponent's trace would then
give the placement to the opponent.

### Variant — a trace moved into or within Past lands next to `Now` · NOT ADOPTED
Pessimistic default; a card that wants free placement says so. Simpler to follow, but "move a trace
within Past" would be pointless unless the card names the place, and it breaks the symmetry with
Future and Pending.

### Variant — Duration counts from creation (D-b) · NOT ADOPTED
A trace with Countdown would use up its Duration while waiting in Future: "Target creature gets
+3 Power this turn. Countdown 2" would expire before it applied.

### Variant — Duration counts only while in Past, pausing outside (D-a2) · NOT ADOPTED
A trace returned from Past to Future keeps only the Duration it had left. Needs a stored "turns
already used" next to the Duration, for little gain.
