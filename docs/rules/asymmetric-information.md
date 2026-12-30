# Asymmetric Information (Pillar 6)

*Champions do not share one view of the board. What each Champion perceives is itself a manipulable, card-driven property.*

**Decisions:** D12, D18, D41, D42, D67, D71, D102, D118, D131, D146, D148, D149, D150, D151, D152, D153, D154, D155, D157, D161, D162, D163, D164, D165, D172, D173, D175, D178, D185 (`history/decisions.md`)

---

## Why this exists
A digital TCG can do something a physical one fundamentally cannot: **give the two Champions genuinely different, actively-manipulated views of the same board.** This is largely unexploited. We treat it as a core design axis, not a garnish:
- **Mimic** — a unit appears to the opponent as a different unit (lies about its identity/stats).
- **The Root** — units that move below the Ground, invisible to the opponent unless one of its actors is near.
- **Shadow** — a region, fixed or moving with its source, where its controller has vision and others do not.
- **Bluffs, decoys, hidden deployment, fog** — all as first-class mechanics.

## Requirements for beliefs about permanents (D173)
What the belief rules below must satisfy. Cards in the Mind follow later.

**Background.** A state is a set of **state variables**: one for each property of each game object, plus the game record (turn, phase, active player, priority). Each has a value from its domain. The world is open: state variables are added when an object comes into being and removed when it ceases to exist. An object exists in a state exactly when its state variables are there; there is no separate variable for existence.

- **B1. Belief.** Each observer has a belief: the states it considers possible, possibly weighted. It covers every property of every object it holds. How it is stored is left to the rules; it need not be one set of values per state variable, so "either the Power or the Health is 2" can be believed. When a rule needs a value, it reads one from the belief; the read may also return unknown. A belief can hold fewer objects than the true state (those the observer never learned of) and more (those that aren't there: a ghost, a decoy).
- **B2. Observation.**
  - **B2a.** An observation is about one state variable: an absolute assignment, a relative assignment or a deletion, optionally with its cause. It can be false, through card text. It counts as observed whether or not the believed or the true value changes. *Why the cause:* two defenders hit one attacker for more than expected; observing the cause tells the attacker which defender it was. A cause may be observed; it doesn't have to be.
  - **B2b.** Every transition from one decision point to the next, caused by an action (activating an ability, or passing), gives each observer a set of observations, received at the next decision point.
  - **B2c.** That set is free of conflicts.
- **B3. Only observations change a belief.** A belief holds the values as if only what was observed had happened, so an unseen change leaves it as it was, and nothing leaks.
- **B4. False values are allowed,** also in values computed from them. The rules need not prevent them.
- **B5. Uncertainty comes from intent.** A belief may be wide only where a card or rule intends to hide that value. Avoid uncertainty that grows as a side effect, spreading from one state variable to another. *Why:* a trade-off — some Elements will be strong at reducing uncertainty, which is worth something only if uncertainty exists.
- **B6. Contradiction.** An observation contradicts a belief when it is impossible in every state the belief considers possible: B believes X has Power 2 and no ability that matters in combat, and observes X dealing 3 combat damage. A plain absolute assignment never contradicts.
- **B7. Contradictions are resolved where something observed explains them** (D185): afterwards the belief considers the observation possible as far as the Pretends on observed objects allow; what nothing observed explains stays unexplained. What is possible is judged against anything the rules allow, never against the true cards, the printed cards or the true state.
- **B8. Every rule works on every belief:** it gives a result also when a read returns unknown or the belief holds a ghost; a neutral seat's Behavior can always decide from its belief.
- **B9. A belief never changes the true state directly;** it only steers its observer's decisions. Every rule is applied to the true state, and the game is decided there.

**How the rules below meet them.** The engine keeps one true state, and every observer's view is computed from it and from entries on its game objects (§The core model). For permanents, every belief is a single state: a Pretend shows one alternative, the rules are deterministic, every difference between the truth and a belief comes from a Pretend or from a condition on something Hidden (§Deduced properties), and a contradiction destroys the observed Pretends that explain it, if any (§Contradiction). What an observer can't observe is Hidden from it, one property at a time — by the intent of the Root, of a Shadow or of a card — and leaves its view; no permanent's value is `?`.

## The core model (D148, D164, D173)
> **There is one true state. Every observer's view of it is computed by the truth's procedure (D182, D185): the observer's base values — the true ones with its Pretend entries — then the lasting effects trace by trace, left to right, as the observer's version of each trace reads. What is Hidden from it isn't shown.** With no Pretend and no Hidden, every observer sees the truth. The observers are Champion A, Champion B, Neutral A and Neutral B. Pretend and Hidden are entries on game objects, one entry per observer and source, granted and removed by assignments like any ability. The game record (turn, phase, active player, priority) is observed by every observer, and no Pretend reaches it.

| | Object | Property |
|---|---|---|
| **Truth** — the instructions | create, delete | assign |
| **Belief** — per observer | an illusion, feign death: outside the prototype | Pretend (§Pretend groups) |
| **Observation** — per observer | Hidden (§Observation) | the certain properties, read directly (§Certain properties) |

**The state** is the game objects with their properties — relations included, as properties pointing at other objects — plus the game record. A Champion's **view** (also called its copy), what the GUI shows it, is its beliefs. The true value and the beliefs can **all differ at once**; a belief is not a redacted copy of the truth. A belief never changes the true state; the only indirect effect is a neutral seat's copy steering its permanents' Behavior.

**Observers (D162).** Each Champion and each neutral seat is an observer. **An observer's permanents** are, for a Champion, the permanents it controls, and for a neutral seat, the Neutral permanents assigned to it (`neutral-permanents.md`). A neutral seat's copy follows the same rules as a Champion's; a Neutral permanent reads it for its Behavior and its visibility checks. No player and no GUI sees a neutral seat's copy — a player learns what a seat knows only by watching its permanents act. A neutral seat has the same belief structure as a Champion, cards included: in this document, a rule about a Champion's belief applies to every observer. A neutral seat has no Mind of its own, so a Hand's content is `?` for it as for the opponent, and it sees a card change section like the opponent does.

**Worked example:** a creature with 2 Power. Champion A casts `Target creature gets −1 Power. Pretend: no effect.` Champion B then casts `Target creature gets +2 Power. Pretend: no effect.` True value: 2 − 1 + 2 = **3**. The creature carries `Pretend [B] Power += 1` (B didn't see A's −1) and `Pretend [A] Power −= 2` (A didn't see B's +2). A believes **1**, B believes **4**. Three different values, live at once.

**Instructions change only the truth (D173).** The primitives are **create** and **delete** — an object's state variables come into being or cease to exist — and **assign(var, expr)**, which sets one state variable; `+=` is shorthand for an expression that reads the variable it writes. An assignment is evaluated once, on the true state. Card verbs (damage, move, gain an ability, …) are aliases of these, and each alias is the **cause** of its assignments (B2a). Granting or removing a Pretend or Hidden entry is an assignment too. A selection evaluated per view ("the creature with the highest Power", as each player believes it) is outside the prototype scope.

**Every belief is one of three kinds (D164):**
- **Observed** (§Observation): which objects an observer can observe at all.
- **Certain** (§Certain properties): the properties that are true whenever the object is observed. No Pretend reaches them.
- **Deduced** (§Deduced properties): everything else, your own permanents included. A deduced value is false only through a Pretend (§Pretend groups) or a condition on something Hidden; it becomes true when a basic instruction observes it (investigate), or when the Pretend's group is destroyed (§Contradiction).

The view tells certain values from deduced ones, and shows where each deduced value came from (`PLAN.md` Track A item 60).

## Observation: one global default (D164)
Which objects an observer observes is one global rule, overridable like any rule:
- **Always:** its own objects in Mind and Island, every magical trace in the Aether, and every terrain.
- **Physical traces (D172):** a basic instruction of a physical trace when it observes the permanent acting or one of its targets; an instruction when it observes one of its basic instructions; the trace when it observes one of its instructions. An observer sees only the basic instructions it observes. A physical trace it doesn't observe is absent from its belief and gives it no priority (`interaction-stack.md` §Priority); an empty instruction or trace is observed by nobody.
- **The parts of an observed trace (D175):** an observer sees only the parts that touch objects it observes — the source, each target and each change, each shown only if it observes that object. The text goes with the **actor**, the permanent whose ability made the trace or the Champion who casts a card: a hidden actor's trace shows neither who nor what. The controller is always shown. The rest is unknown (§Traces). In the Root, Root sight decides it per instruction (§The Root Slice).
- **A melee attacker is seen while it attacks (D175):** an attacker within distance 1 of the terrain it attacks is observed by the attacked entity while its Attack is in Pending. A hidden ranged attacker stays Hidden, so it can't be Defended (`interaction-stack.md` §Combat integration).
- **Never:** the opposing cards in Hand, Library and Discard.
- **Island:** every opposing permanent that isn't Hidden from it.

**Hidden [observer] (D173, D185)** is an entry on one property of a game object: the observer knows the property has a value, but not which. On a permanent it is its **location**: the permanent isn't drawn for that observer, and nothing about it is observed; plain "Hidden" on a permanent means Hidden location. On a card in Hand it is its **content**: the card is drawn as a back. **No Hidden sits on a value that is added to something** (Power, damage), and **a condition that reads a Hidden property is false** in that observer's view. Hidden and Pretend stay separate: a Pretend is a different value, which a contradiction can destroy; a Hidden entry never is. **Every change to a Hidden object the observer misses becomes a Pretend for that observer**, in a new group whose source is the trace that made the change (D178); in the Root, for an instruction that names the permanent, Root sight's own clause does this instead (§The Root Slice). Hidden is granted and removed like any ability — printed on a card ("Invisible Assassin. Hidden. Loses Hidden when it attacks."), granted by a lasting effect while its condition holds (the Root, §The Root Slice; Shadow, §Shadow), or by an effect. A lasting effect applies to an object as it is created, before any observer is shown it, and in every sweep after that (D185), so a Hidden entry appears the moment its condition becomes true and is removed the moment it turns false; its source is the ability, its cause the instruction. A contradiction never removes it (§Contradiction), and acting doesn't either: only its own condition or a card's clause does (D175). **Each source grants its own entry** (D175), and an object is Hidden from an observer while any of them remains: a creature in the Root that also carries a Shadow stays Hidden when an enemy comes within distance 1, and after it Ascends. Whether an observer observes is computed from the true state, whatever its belief holds. **Effects override the default** for a terrain or a permanent; when several do, the later one counts. **Setup** is the instruction that shows the starting cards' backs.

**A location is two properties:** a permanent's terrain and its Slice, changed and read independently.

**Sight lost (D173)** is a Hidden entry being granted: the permanent leaves the observer's view. Every change to it the observer then misses becomes a Pretend (§Deduced properties), so its values stay what the observer last believed; an observed change still reaches it as usual — a trace naming it, an effect on every permanent of its kind. When the entry is removed, the permanent is back in the view, its location true, its other values as the observer believes them: light reveals nothing else (D185). A creature that walks into a one-hex Shadow leaves the opponent's view, though the opponent could know where it is; the player remembers that, the view doesn't.

**Moves.** A move's trace names its creature to every observer who sees the trace and observes the creature (§Observation, D175); its destination follows §Traces.

## Certain properties (D164)
A certain property is true in an observer's copy whenever the observer observes the object:

| Object | Certain properties |
|---|---|
| Own card in Hand | section, position, name, ID, timestamp, `source`, traits, cost, Speed |
| Own card in Library or Discard | section |
| Own permanent | location, instance, name, traits, controller |
| Another observer's permanent | location, instance, controller (controller only together with location, `PLAN.md` Track D item 74) |
| Terrain | the capacity of each Slice |
| Trace | section, position, controller, Duration; its name for its activator; `source` as instance while the observer observes the source (D175) |

**Observing a permanent identifies its instance,** not only its name; two identical creatures are never confused. No Pretend reaches a certain property, the game record or a Hidden entry. **An observed location can't be pretended** — location decides whether a permanent is observed at all; an illusion uses a decoy, a real permanent with a Mimic face (`PLAN.md` Track D item 75). Terrain Mimic is Track D item 76.

## The Root Slice is structural hidden space (D12, D78)
A hex has three vertical Slices, bottom to top (Root / Ground / **Sky**); the **Root Slice is hidden by default** through a default ability of every terrain, **Root sight** (D173, D178, D185), a lasting effect at the Setup trace for terrain:

> – For each observer with no actor in the Root within distance 1 of this terrain, every permanent in this terrain's Root has *Hidden [that observer] location*.
> – Whenever a trace is created, each of its instructions that names a permanent in this terrain's Root gains *Pretend [each observer with no actor in the Root within distance 1 of this terrain]: no effect*.

An instruction is the unit: it is pretended with everything it names, while the trace's header (controller, source, action, position, Duration) stays as §Observation says. The Pretend follows §Deduced properties: a one-time instruction leaves the difference on the base values it changed, a lasting one acts only through the sweep. It is granted only when the trace is created, so what an observer has seen of a trace only ever moves towards the truth: a buff B watched being cast stays in B's view after its target descends. Light falling on the permanent ends its Hidden location, not the Pretends: those go only by contradiction. An observer's actors are the Champion, Companions, Creatures and Structures it controls; Neutral A's are those associated with Neutral A, likewise B (D178). A card can change or remove it on one terrain like any ability. This makes concealment a *structural* part of the board, not only a card effect.

**The Subterranean keyword (D42)** bundles this structural concealment together with the ability to be in the Root Slice at all — a Unit without Subterranean can't go there by default, so the concealment and the access gate are one package. A card effect can still put a non-Subterranean unit into the Root Slice, and the same concealment applies — concealment belongs to the *Slice*, not to the keyword.

**Proximity (D67, D178)** is per *observer*, not per creature: any of its actors in the Root at distance ≤ 1 gives it sight there, recomputed in every sweep and lost again the moment that presence leaves. Every actor sees itself, so a Structure in the Root can always be activated; a Remnant or a loose Item gives no sight, and one of your own in the Root is Hidden from you unless one of your actors is near. Sight in the Root comes only from the Root: an actor on the Ground above doesn't see it (a card may grant that). It costs a real, killable actor, so it's a bounded, costed way to "bring light into the dark." **This is why entering any Slice is blind exactly when the acting Champion has no presence already covering the destination** (`overview.md` §4) — not an "Ascend is safe, Descend isn't" rule: Ascending into a Ground hex in a Shadow is as blind as any Descend, and a Descend next to one's own Root scout is safe.

## Shadow (D178)

**Shadow** (working name) is the keyword for an area of darkness: **Shadow(area, Slice group, sight)** reads "Permanents in [Slice group] within [area] are Hidden from every observer other than this ability's controller that has no actor in [Slice group] within distance [sight] of them."

- **It hides every permanent in it,** whoever controls it, from every observer but its controller; for its controller the rules are as if it didn't exist.
- **Sight** is a distance of at least 0, so every observer still sees its own actors in it.
- **The Slice group** is the Root, or Ground and Sky (the default); only actors in that group give sight.
- **The area** is a named shape (`PLAN.md` item 110): `Shadow(Circle(Goblin Scout #42, 2), Ground+Sky, 0)` covers radius 2 around the Scout and moves with it.
- **Where it sits:** on any permanent, or granted to terrains — then controlled by the terrain's controller, and it ends when that changes (D175).

## Concealment ends only by its own condition or clause (D178)

There is **no base rule** that attacking, entering or acting reveals what is hidden. A Hidden entry ends only when its own condition turns false or a clause on its card ends it (D175). Contact is handled by the sight conditions: in the Root and in a Shadow, an enemy actor that enters the hex is at distance 0 and sees (with sight 0 or more), and a melee attacker next to it sees only if the sight distance reaches it — otherwise it attacks blind. A card that wants more says so ("Loses Hidden when it attacks."). A Mimic face collapses by its own rules (D131).

## Example mechanics (seed — flesh out later)
| Mechanic | Truth | What the opponent perceives |
|---|---|---|
| **Mimic** | A 5/5 dragon | Appears as a common 1/1, until it is revealed or its own collapse applies |
| **The Root** | A unit on hex X moving below the Ground | No unit visible unless the opponent has an actor in the Root nearby |
| **Shadow (region)** | Real units maneuvering inside | Units inside are Hidden from the opponent |
| **Decoy** | A creature still in the dark | Seen walking out on the other side (Pretend on its location) |
| **Scry/Spy** | Opponent's hidden info | *You* gain knowledge the opponent doesn't know you have |

## The consistency problem & belief model (D18)
The hard core of pillar 6 is not *hiding* a fact but keeping a *false view internally consistent* — and defining what happens when reality contradicts it.

**Governing principle:**
> **Players believe what they see. A lie holds until an observation contradicts it; then the whole lie is gone for that observer.**

- The engine **never fabricates a consistent alternate reality** (rejected: infinite regress, unbalanceable, not authorable). **Cards author what the opponent sees** (Pretend, below); the engine applies it and does nothing to back it up.
- **No deduction engine.** Deduced beliefs change only by carrying out traces, by observation and by contradiction — a sound but incomplete picture by design. The engine enforces a **small, finite, documented set of conservation laws** (e.g. a payment can't take the opponent's count of a mana pool below 0, D157). **All other deduction is the human's.** The mind-game lives in the player, not the CPU.
- **A lie is cheap until reality tests it.** A pretended stat holds until an outcome diverges (unexpected damage, or a fall the belief said wouldn't happen); a claimed cost holds until conservation can't reconcile it. A consistent lie may never be tested at all.
- **Every hidden-information ability may state its own collapse (D131).** A concealment, a Mimic face or any other ability that creates hidden or false information may state when it collapses and what part of it collapses; what is revealed must fit what the observer saw.
- **Reveal (keyword, D102)** sets one player's belief about an object equal to its true value, on purpose. It is a one-time event, not a lasting state.

## Deduced properties: carrying out traces (D164, D173)
**Every difference between the truth and a belief comes from Pretend and Hidden on traces and on base values (D185).** An observer's view of an instruction is what the instruction would do as that observer believes it — its believed content, on its believed values. **A Pretend goes where the true effect goes:**
- **A Pretend on a trace with a one-time effect** (§Representing deception): each observer resolves its own version of the trace, and the difference is stored as a Pretend on the object's base value, linked to the trace's Pretend (§Pretend groups). It stays after the trace fades: Mirage Might leaves `Pretend [B] Power += 1` on its target.
- **A value computed from a pretended value** ("+X Power, where X is Z's Power", Z's Power pretended): each observer computes it from its own belief, and the difference is stored the same way, joining the group of the Pretend it read (example in §Pretend groups).
- **A Pretend on a permanent's trace is a Pretend on its base values,** its list of abilities included: a Mimic face, a fake ability. A lord's bonus then applies on top of the face, whatever the order of the traces.
- **A Pretend on a trace with a lasting effect stays on the trace** and acts in the observer's sweep at the trace's position, newcomers included. Nothing is stored on objects; it ends with the trace.
- **A missed change** on an object Hidden from the observer gives a compensating Pretend, in a new group whose source is that trace; so an unseen change leaves the belief as it was (B3). In the Root, for an instruction that names the permanent, it comes from Root sight's clause; otherwise it is part of what Hidden means (§Observation, D178).
- **A condition on a Hidden property** is false in the observer's view (below).

**Rule steps without a trace** — the death check, the recharge, the pool reset — run on the true state; a creature the observer's view expected to fall that is seen standing, or the reverse, is a contradiction (§Contradiction). The game ends on the true state.

The defaults, which card text may override:

- **Start of game.** Every belief equals the true value, except Library content (`?` for everyone) and Hand content (`?` for the opponent). Permanents in the Root at the start of the game are outside the prototype (`PLAN.md` Track D item 53).
- **Draw** moves the card into the Hand in every copy and reveals its content to its owner; a Champion who can't tell which card moved follows §Cards you lose track of. A secret draw is "Draw a card. *Pretend:* no effect".
- **Discard and mill** move the card into Discard in every copy and keep its content beliefs (D161): a milled card stays `?` for everyone, a discarded card stays known to its owner. A card that wants a card seen says *reveal*. Most cards in Discard are known anyway, because they got there by a cast (below).
- **Cast** creates its trace with its content true (the opponent sees what is cast while it observes the casting Champion, D175), unless the card's Pretend says otherwise.
- **Creating an object from a predecessor** — cast, resolve, Bounce, Remand, Flicker, put, copy — **copies each belief once** from the predecessor: a computed value takes its input's belief, a value with no predecessor (a target, drain at its entry value, D160) is true, except that a trace shows its targets by observation (§Traces). The cast card in Discard is therefore exactly as known as its trace; after the creation the two are independent.
- **An ordinary change** (+1 Power, damage, a refresh) gives every observer who observes it the same result, so where no Pretend is involved the views stay true. This holds for your own permanents too: damage from a creature whose Power is pretended shows the pretended amount on your own creature.
- **Targets are trace content.** A trace names its targets, and a Pretend may name others ("Pretend: another target creature gets +1 Power", a second target chosen at cast). **A non-targeted effect names nothing:** it runs on the truth, and each observer sees its changes on the objects it observes (D175).
- **The death check** runs on the true state (above).
- **Gaining a permanent or stealing a card** observes what is certain for your own objects (§Certain properties); the content beliefs carry over. Nothing else moves with it: what the old holder knew stays in its copy.
- **Durations are certain:** a trace's Duration is the same in every copy, so an effect ends everywhere at once. A pretended Duration is outside the prototype (`PLAN.md` Track D item 83).
- **A condition that reads a property Hidden from the observer is false** (D173, D185) — the location of a Hidden permanent, the content of a card in an opponent's Hand — on a basic instruction, in a selection or on a modifier, and so is one that reads a `?`: "+1 Power while in a Forest" is inactive in the view of an observer the permanent is Hidden from, and so is "+1 Power while not in a Forest". Pretends apply to base values and abilities; a value a modifier computes from a condition is computed in the view.
- **The mana pool (D156).** Every other observer's belief of a pool is one count; the holder's copy holds the counts per kind. A credit raises the count by the terrain's production and flips its drawn flag in every copy; add mana raises it by the believed amount; a cost lowers it by the believed pips; the owner's Refresh phase sets it to 0. Pretended costs and gains reach the other observers' copies, true ones don't; color is never checked.

A belief is never disjunctive ("either this one or that one"): every update lands on one object per copy.

**Objects in a belief.** For permanents, a view holds exactly the true permanents that aren't Hidden from its observer: a deletion the observer misses deletes the permanent in its view too, which shows nothing, since the permanent was Hidden from it anyway (D173). A belief that holds a permanent that isn't there (an illusion) or lacks one that is (feign death) is outside the prototype. A decoy is a real permanent with a Mimic face. **A ghost** — an object a belief holds that isn't there — can't be targeted: it fails the visibility check at binding (`interaction-stack.md`).

**Cards you lose track of (D154).** A card belief always has one section, possibly false, so the counts of Library, Hand and Discard follow from the objects in each belief; its position may be `?`. When an instruction moves a card a Champion can't identify — a draw from a Library whose order it doesn't know — every card in that section whose position the Champion doesn't know becomes **anonymous** for it: every belief about it except its section is forgotten. Example: A shuffles a known Bolt into its Library — section Library, position `?` for both. A draws and sees the card, so A's beliefs stay certain; B sees only a card leaving the Library, so every card B knew there with an unknown position, the Bolt included, becomes anonymous. A card whose position B knows (put on top) stays identified.

**Traces (D155).** A cast trace's content is true for everyone unless the card's Pretend says otherwise, and the cast card in Discard is believed as its trace is. An ability trace is created from its permanent's ability, so each copy is copied once from that Champion's belief of the ability (D140) — automatically. **An ability a copy doesn't believe the permanent has** shows in its trace as it truly is, unless the ability carries its own Pretend; using it is a contradiction (§Contradiction), so a Mimic believed to be a Goblin that uses a Dragon ability loses its face. **A trace shows each target only to observers who observe it** (D175): a permanent target only to those who observe the permanent; a location target — one Slice of one terrain — only to those who observe that Slice, which a Champion does where it would observe a permanent it doesn't control. **In the Root, Root sight decides it, one instruction at a time** (§The Root Slice, D185). **Elsewhere, the unknown parts are Pretend entries on the trace** — `Pretend [B] target=unknown`, `source=unknown`, `text=unknown` — **decided once, when the trace is created** (one-way update when a part becomes observed: variant in `playtest-variants.md`). A change on an object the observer doesn't observe is a difference derived from them and joins the trace's group (§Pretend groups), so a later contradiction can reveal the whole trace. A physical trace an observer doesn't observe at all carries `Hidden [observer]`, and what it changed becomes Pretends in its group: an unseen move gets one for the Energy it spent; its location needs none. This `unknown` is a part of a trace, not a value of a permanent, and doesn't spread. A move inside a Shadow by a creature the observer doesn't see leaves no trace for it (§Observation); a move out into the light shows its destination. A visible effect still hints where its hidden source is. **Values in a trace come from beliefs:** "damage equal to its Power" takes each Champion's belief of that Power (D140), whether fixed at activation or computed at resolution.

**Bonds** are true in every copy.

## Pretend groups (D165, D173)
**A Pretend entry** sits on a game object and changes one property for one observer: `Pretend [B] Power=2` (absolute) or `Pretend [B] Power += 1` (relative). A view applies its observer's entries where the true effect applies (§Deduced properties, D185): entries on base values before the sweep, in the order they arose — an absolute entry hides what came before it, and a later entry or observed change applies on top — and entries on a trace with a lasting effect at that trace's position in the sweep. Pretend reaches every property except the certain ones (§Certain properties), the game record and Hidden.

**A group** is everything one source did to one observer's belief: the entries it granted and the differences derived from them (§Deduced properties), possibly on several objects. Every entry records its group, and every group its source. A card's `Pretend [B, nA, nB] Power=2, Health=1, Name=Goblin Scout` is shorthand for three groups, one per observer. A group is only ever destroyed as a whole, never altered; destroying it removes its entries, and the view falls back to the truth with the remaining entries. An observed absolute assignment leaves older entries on that property in place; they change nothing until their group goes.

**Who sees an entry.** Never the observer it names: B sees what its Pretends do, not the entries. A Pretend entry is shown only to the controller of its source, a Hidden entry only to the controller of the object it sits on. So Neutral A can't tell that B is fooled.

**Example: a value computed from a Pretend.** Dragon Z is truly Power 5 and carries `Pretend [B] Power=2` from its Mimic; Y has Power 2. A casts "Y gets +X Power, where X is Z's Power", and B observes it. The truth gives Y 7; B would get 2 + 2 = 4, so Y gets `Pretend [B] Power −= 3` in the Mimic's group for B. Had B missed the instruction, Y would get `Pretend [B] Power −= 5`, in a group whose source is A's trace.

**A Pretend on a trace and the difference it stored on a base value are linked** and destroyed together (D185), so B's Aether and B's belief never disagree about one lie. Beyond this link, groups are under review (`PLAN.md` item 99).

**One Pretend is one group per observer,** so what is revealed together is card design: a card that wants its Flying to surface without its face uses two Pretends.

## Contradiction (D146, D164, D165)
**What is observed:** the certain properties (§Certain properties) and **the damage a creature takes** — up to what makes it fall, so damage beyond lethal doesn't show — each only for objects the observer observes. Nothing about an object is observed if the object can't be observed.

**When an observation contradicts an observer's view, that observer's observed Pretends are destroyed until it fits (D173, D185).** Only Pretends on objects the observer observes can go: traces in the Aether, permanents it sees. Take them newest first. Skip an entry on a property the contradicted instruction didn't read, its checks included, or one whose removal doesn't move the view towards the observation; otherwise destroy its group and check again, and stop as soon as the observation is possible or none is left. **What nothing observed explains stays unexplained:** the observer sees what it observed, and nothing else changes. Y hitting for 3 where B expected 2 may come from a bonus in the dark or from a bluff that has ended; the game doesn't pick one for B. A hidden explanation never competes with an observed one: if Y truly has 4 through a visible bluff and a hidden lord, and fells a creature with Health 3, the bluff is revealed. **A destroyed group is revealed whole,** on every object it covers — a caught lie shows everything its source did to that observer, the source's trace included while it still exists. A trace that has resolved or faded is not revealed ("the magic reaches too far into the past to see its cause"); its group still goes. Whether an observation contradicts a belief is judged against anything the rules allow, never against the true cards, the printed cards or the true state. Other observers keep their Pretends until they observe a contradiction themselves.

**Example.** B secretly turned the ability "target creature gains 3 Health" of A's creature Z into no effect: Z carries `Pretend [A] ability = "target creature gains 3 Health"`, and B's trace is secret for A. A activates the ability on its creature Y; A's view gives Y 3 Health, so Y gets `Pretend [A] Health += 3` in the same group. Y falls in combat where A expected it to live. Newest first, Y's entry is on the Health the combat read, so the group goes: A sees Y's true Health and Z's true ability, and B's trace too if it is still in the Aether. A lie that fits every observation stays. Rule steps never reveal: a contradiction needs an observation.

Typical contradictions:
- **A creature takes more or less damage than the view expected.** B believes X has Power 2, truly 3; X hits B's creature K (Health 4). K takes 3 damage, B expected 2: the group behind X's Power goes, and B sees X's true values and its true card.
- **A creature lives that the view expected to fall, or falls though the view expected it to live.** It is observed standing or missing.
- **A creature spends more Energy than the view believes it has** (its trace names the creature to every observer who sees it).
- **A payment takes the view's count of a pool below 0** (D157).
- **A permanent takes an action the view believes illegal.** A check reads static abilities like any other property, so the groups behind what the checks read go. Each check names them: a move (Move, Ascend, Descend) reads Flying and the terrain's Move surcharge; an Attack reads Ranged; the timing of an activation reads Haste. Example: a Dragon with Mimic: Goblin, believed to have no Flying, enters the Sky — the Mimic's group goes.
- **A permanent uses an ability the view doesn't believe it has** (§Traces).
- **A check that reads an identity property** (name, type, traits) comes out differently than the view expected: "Destroy target Goblin" fizzles on a Dragon with Mimic: Goblin, and the Mimic's group goes. A separate Pretend on the permanent stays.

**A contradiction never removes Hidden (D151, D173):** a ranged creature in a Shadow whose Power bluff is caught stays Hidden, though the range check read its location. For cards, a belief that is `?` because nobody observed it stays `?`.

**A combat is compared once.** Its damage in both directions is one instruction (D13), so the comparison runs after all damage and falls together; a bluff can't surface between attack and return damage. A keyword like First Strike splits the damage into two instructions, each compared on its own.

**Costs.** A cost that changes something an observer sees (felling a visible creature, an unbond, Health paid as damage, D147) shows that change. The reset at the owner's Refresh phase sets the pool to 0 in every copy, so an untested mana bluff is never revealed afterwards.

## Representing deception: Pretend, Mimic, ChooseOne (D18, D150)
**Pretend is the one deception mechanism.** A card states its true effect and, after *Pretend*, what everyone else sees; they believe it. Written out, it names whom it fools — `Pretend [B, nA, nB] …` — by default every observer but its caster: the opponent and both neutral seats (D162), so four casters give four different wrong versions. A card's Pretend is a Pretend entry on its trace's content, granted at cast; the observers it names don't observe the entry itself, only the content it shows them, and each gets its own group (§Pretend groups). For a permanent's own Mimic, the caster is its owner, not its current controller.

```
Mirage Might    Target creature gets +0 Power.  Pretend: target creature gets +1 Power.
```

**Secret and concealed are forms of Pretend:** *secret* is "Pretend: no effect" — the opponent doesn't even see the target; *concealed* is "Pretend: does nothing to target creature" — the target is seen, nothing seems to happen. An effect never turns a belief into `?`; `?` is for what nobody has seen, or what a Champion lost track of (§Observation, §Cards you lose track of). Cards may name these forms with different keywords; that is card wording, one mechanism in the rules. Pretend works on any deduced property — on the location of a creature the opponent can't see too, moving its belief.

**Every view follows the trace as its observer believes it reads.** So deceiving a player about an ability's text carries into everything the ability does, with no extra rule.
**Pretend on a creation (prototype, D155).** Creating a permanent is never hidden: a Pretend may only show a different permanent — a Mimic face, or "create 2 Fire Warriors. *Pretend:* create 2 Water Elementals". Every permanent is therefore in every belief, with values. An ability may carry its own Pretend, for deception beyond what the beliefs about its permanent already give.

**`ChooseOne[…]`** — a modal effect; the caster picks, and the choice is trace content: every observer sees it, unless a Pretend shows something else (D173). **Mimic X** is a keyword for a Pretend on the cast that shows X (D173): "5/5 Dragon. Mimic Goblin Scout" — every view but the true one and the caster's reads Goblin Scout, so the permanent carries one entry per property X differs in (`Pretend [B, nA, nB] Power=2, Health=1, Name=Goblin Scout, …`), and the card in Discard follows (D140). A permanent's name isn't certain for other observers, so the face holds until a contradiction destroys its group (§Contradiction), its own stated collapse applies (D131), or a reveal; then everything it hid is true again. The face must be plausible: a Flying Dragon entering the Sky as a Goblin is caught at once. A Pretend that shows a different card type without Mimic is outside the prototype (`PLAN.md` Track D item 81).

**Worked card:**
```
Deceptive Boon   cost {mana 2}
  ChooseOne[ target creature gets +2 Power , target creature gets +3 Health ]
  Pretend: target creature gets +3 Health
```
The honest cast and the +2-Power bluff are **indistinguishable** to the opponent. Plausibility of the pretend is the **designer's** job (pick something a real card could do); the engine only enforces conservation.

## Architectural consequences (real costs, accepted now)
1. **Networking is server-authoritative and view-redacted.** Clients receive only their own view — never true state. A modified client must be unable to reveal hidden info. (Reinforces the deterministic-core + server-authority design; kills any trust-the-client shortcut.)
2. **The engine emits per-observer event streams.** One true event → up to N transformed/redacted events, one per observer. "Unit moved into a Shadow" may be a full event to its owner and absent (or a vague signal) to the opponent.
3. **AI must handle imperfect information.** Proper play needs belief states over hidden facts — genuinely hard. Prototype AIs may see true state to function, but that is *unfair by construction* for a deception game; the AI's perception must eventually be gated to its own view.
4. **UI renders a view, never true state.** Two clients, two renderings. Replays are also per-observer (or an omniscient "director" view for post-game review).
5. **Hotseat caveat.** Shared-screen hotseat conflicts with hidden info (both players see everything). Options: a "pass-the-device / hide screen" step, or degrade hidden-info fidelity in hotseat only. Affects mode ordering (see PLAN §5).

## Invariants vs. mutable
- **Invariant (never removed):** a true state exists; a per-observer view layer always exists; every Champion always has *some* view; the server is the sole authority on true state.
- **Mutable (card-driven):** what any observer sees, what any object appears as, what any region reveals/conceals, what knowledge a Champion holds.

## Open questions
2. **Bluff economy:** can a player deploy face-down/unknown units generally, or only via specific cards?
3. **Fairness of information:** do players get told *that* they lack information (e.g., "there is fog here") or can information be hidden so completely they don't know to look?
4. **Reveal / view-merge (D12):** when a "reveal" effect exposes the hidden **below** layer, how does the owner's hidden sub-view merge into the opponent's view — *scope* (one hex / region / all), *duration* (instant snapshot / lasting), *granularity* (existence only / full identity)? Structurally already supported (reveal = a visibility-modifier on the perception layer); the mechanic shape is the open part.
5. **Which static abilities each check reads** — named per check for now (§Contradiction); ability types may take this over (`PLAN.md` Track C item 10).
