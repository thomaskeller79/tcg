# Mid Level — Brainstorm

*Not rules. The mid-level pass of the Element identities (`PLAN.md` Track C item 1): the core mechanics every Element needs, broken down by zone, and which Elements own which concept. The high-level identities are in `element-identities.md`; leftover card ideas in `idea-backlog.md`. Card texts here are prototypes, without costs, to feel out whether the Elements play differently.*

**Status:** Mind and Aether agreed with the user; Island in progress · **Date:** 2026-11-26

**Guidelines for the pass:**
- **Concepts, not atoms.** Concepts are built from five basic operations on objects. A combined effect is its own concept only if its parts depend on each other (they act on the same cards, or one part's result feeds the next). Independent parts ("you draw, the opponent discards") make a multi-Element card, not a concept for one Element.
- **Every Element interacts with every zone** in its own fun way, where it fits. Not a strict rule: an Element that doesn't fit a zone may skip it.
- **The Mind is non-negotiable:** every Element has a fun way to interact with it. Card advantage is not forced onto every Element; assign it only where it convinces.
- **Imbalance per zone is fine** as long as the Elements weaker in one zone are stronger in another (Ice, Darkness and Water lead in the Mind; Fire, Air and Earth should get something back on the Aether and the Island).

---

## The Mind

### What the sections mean

The **Hand** holds the thoughts a Champion has now and can act on. The **Library** holds what it can do in principle, its possible futures. The **Discard** holds what it did or let go of, its memory. So forced discard is forgetting an option, and destroying a card in the Discard is forgetting what happened.

**Time in the Mind:** the Discard (past) is Ice's, with Water; the Hand (now) is Earth's; the Library (future) is Fire's. In the Aether, Fire and Ice span the whole timeline between them and Earth holds Pending, the now.

### Basic operations

Five operations on cards: **create, destroy, move, see, change.** The Mind's six sections are Library, Hand and Discard, own and opponent's.

- **Create.** Two dimensions: where the content comes from (nothing — the card text names it —, a card, a permanent, a trace) and whether that source stays (copy) or ceases to exist (transform). Six kinds: **choose, copy a card, copy a permanent, copy a trace, bounce** (transform a permanent), **remand** (transform a trace). A card transforming into a card isn't creation but a move. Each kind can land in any of the six sections; filters (card type, cost) are settings, not new kinds.
- **Destroy.** A card ceases to exist. Destroying the opponent's cards is the harsher grade of the matching move (hard discard of discard, burning the Library of mill) and goes with it. Destroy keeps two concepts of its own: destroying own cards as a cost, and erasing the opponent's Discard.
- **Move.** Five dimensions: from (Library, Hand, Discard), to (the same three; the same section rearranges), whose Minds (own to own, theirs to theirs, theirs to yours, yours to theirs), which card (by position — first, last, fixed —, chosen by the mover, chosen by the owner, random, every card matching a filter), where it lands (first, last, chosen, random).
- **See.** Which cards, who learns them (you, the owner, everyone), how long (once or lasting), which card. Its opposite is **hide**: a known card becomes unknown again.
- **Change.** Which property (cost, Element, type, name, traits, abilities, Power, Health, Energy), which cards, how long. A card's trace and permanent are read from its current state, so a change made in the hand carries onto the board.

### Concepts and owners

| Element | Card advantage and card quality | Against the opponent | Change and see |
|---|---|---|---|
| **Light** | Selection; tutor for any card; split choice; put back, on top in the chosen order; self-mill that sees the milled cards | — | Reveals to everyone; acting on what is revealed |
| **Fire** | Discard then draw (rummage, wheel); impulse draw; draw paid with damage; blind self-mill as a sacrifice; its own Discard as fuel | Random discard | e.g. Haste for creatures cast this turn |
| **Metal** | Restricted tutors (e.g. Equipment, parts); Structures that draw each turn; conjure (with Earth); arranging its own Library | — | — |
| **Earth** | Conjure (with Metal); copying cards in hand; hand order; hand size; tutor for its big creatures and Structures | — | Strong at improving cards in hand; in the Aether: rooted traces in Pending |
| **Darkness** | Plain draw | Forced discard, you pick | Curse (probably); looks alone and unobserved; hides |
| **Ice** | Recursion with Countdown; delayed draw | Tax; lock | Reads the opponent's Discard |
| **Water** | Quick recursion | Mill (with Air); soft junk; meddling with the Library (tentative) | — |
| **Air** | Draw then discard (loot, filter); put back, on the bottom | Mill (with Water) | Discount |
| **Every Element** | Cycling | — | Changing card properties, each with its own effects; prove; Pretend |

**Light — seeing the futures.** Darkness has knowledge, Light has wisdom (user, 2026-12-17): Darkness has more cards and knows what others don't; Light knows which card is the right one. That is its tutor, selection, put back and prophecy; wisdom needs no mechanic of its own.
- **Tutor for any card:** Light sees every possible future and picks the one it needs. Other Elements have restricted tutors (Metal for its parts, Earth for its big creatures and Structures).
- **Selection:** sees possible futures and takes the true one. Card quality, and card advantage when it takes more than one. *"Reveal the top 4 cards of your Library. Put 2 into your hand and the rest on the bottom."*
- **Split choice:** open and interactive, the truth decides. *"Reveal the top 5 cards of your Library. An opponent splits them into two piles. Put one pile into your hand and the other into your Discard."*
- **Put back** (shared with Air): Light plans. *"Draw 3 cards, then put 2 cards from your hand on top of your Library in any order."*
- **Self-mill** (shared with Fire, Light–Fire's shared ground): for Light it's a view into a possible future that gains from what was milled; Light learns the cards and gains less than Fire. *"Mill 3. Reveal them. Draw a card for each Light card among them."*
- **Revealing to everyone:** the opponent's hand, the top of a Library, lasting reveals. Truth for all.
- **Acting on what is revealed:** Light's cards act on revealed cards, in any section; only a card that says so allows it — the mirror of Darkness's hidden hand. Light reveals its own cards on purpose and gains from it. *"This costs 1 less while it's revealed."* *"Reveal the top 3 cards of your Library. They stay revealed. You may cast revealed cards from your Library."* *"Reveal a card from your hand: the next spell you cast this turn costs 1 less."* *"Cast target revealed card from your Discard."* "Revealed" isn't a rules term yet; see Open.

**Fire — spending the future now.**
- **Discard then draw:** a blind gamble, throwing the hand into the fire. *"Discard a card, then draw 2 cards."* Wheel: discard the hand, draw that many.
- **Impulse draw:** now or never. *"Draw 2 cards. They gain 'Discard this at end of turn.'"*
- **Paid draw:** the Champion is fuel too. *"Draw 2 cards. You take 2 damage."*
- **Self-mill:** a sacrifice. Fire doesn't learn the milled cards and gains more than Light.
- **Its own Discard as fuel:** destroying its own cards in the Discard to gain something.
- **Random discard:** Fire burns what it hits, not what it aims at.

**Metal — making and planning.**
- **Restricted tutors:** finds the parts the machine needs, such as Equipment; every Element can have tutors restricted to its own kind of card.
- **Engines:** Structures that draw a card each turn. A creature that draws is triggered draw, which every Element has in its own way.
- **Conjure** (shared with Earth): making cards. Cheap to get, paid for again when cast — investment.
- **Arranging its own Library:** setting up the next draws in the order the plan needs.

**Earth — holding the present.**
- **Conjure** (shared with Metal): what the land grows; Earth's ramp pays for the cards. *"Create 3 Brandenburgshire Soldier cards in your hand."*
- **Copying cards in its hand**, conjure's twin.
- **Hand order** and cards that reward it: *"This costs 1 less while it's the first card in your hand."*
- **Hand size:** holding pays. *"+1 Power for each card in your hand."*
- **Improving cards in hand:** every Element can, Earth is strongest at it — cards grow while held.
- **Tutor** for its big creatures and Structures (a restricted tutor; the tutor for any card is Light's): the ramp finds its payoff.
- **In the Aether:** rooted traces in Pending — hard to counter, delay or redirect.

**Darkness — the hidden hand.**
- **Plain draw:** a full hand is an army of options nobody can count. *"Draw 3 cards."*
- **Forced discard, you pick:** making the opponent forget an option. *"Target opponent reveals their hand. Choose a card from it. They discard it."*
- Plain draw and forced discard are Darkness's staples in the Mind.
- **Curse** (probably): the hidden mark, moved to the hand — a hidden drawback on an opponent's card.
- **Looking alone:** sees the opponent's cards without anyone else learning them, and maybe without them observing that it looked.
- **Hiding:** makes known cards unknown again.

**Ice — keeping the past.**
- **Recursion with Countdown:** what was played comes back, slowly and once. *"Choose 2 permanent cards in your Discard that aren't the source of a permanent on the Island. They gain 'Mana cost: cast this from your Discard, then destroy this.' and 'Countdown 4.'"*
- **Delayed draw:** later, but more. *"Draw 3 cards. Countdown 4."*
- **Lock:** freezing thoughts — a card can't be cast for a while.
- **Tax:** the opponent's cards cost more. With counter and lock, Ice risks being no fun to play against; handled in card design (e.g. tax mostly from permanents the opponent can remove), not by taking tools away.
- **Reading the opponent's Discard:** their hidden past.

**Water — flow, poison and forgetting.**
- **Quick recursion:** no Countdown, it keeps flowing. *"Return target card from your Discard to your hand."*
- **Mill** (shared with Air): constant dripping wears the Library down; a milled card is unknown even to its owner.
- **Soft junk:** poison in the Library — useless cards created in the opponent's Mind, possibly looking like real cards until drawn. They hurt only by being dead cards: one doesn't matter, many do. A weaker forced discard: instead of losing a card, the opponent draws a useless one (user, 2026-12-17).
- **Meddling with the opponent's Library** (tentative): putting their best card on the bottom.

**Air — letting go.**
- **Draw then discard** (loot, filter): sees more, lets go of what doesn't fit. *"Draw 2 cards, then discard a card."*
- **Put back** (shared with Light), on the bottom: doesn't keep what doesn't fit. *"Draw 3 cards, then put 2 cards from your hand on the bottom of your Library."*
- **Mill** (shared with Water): blowing the top of the opponent's Library away.
- **Discount:** Air holds little terrain and so has little mana; Earth ramps to more, Air needs less. Possibly a general theme for Air.

**Every Element:**
- **Cycling:** a keyword on any card, a safety valve for a card dead in the current game.
- **Changing card properties:** each Element its own effects where they fit (Earth strongest).
- **Prove:** revealing a card of your own as a condition or cost.
- **Pretend:** secret draws and other hidden card moves ("Draw a card. *Pretend:* no effect."). Pretends belong to no Element; Light breaks them.
- **Triggered and scaling draw** ("whenever you do X, draw a card", "draw a card for each …"): each Element with its own X.

### Ratings

Excitement and power of each Element's card advantage and card quality, 1–5, rated before the last assignments (put back, mill, see, junk, erasing, tax, lock, the Earth package).

| Element | Excitement | Power |
|---|---|---|
| Light | 3 | 4 |
| Fire | 4 | 5 |
| Metal | 5 | 4 |
| Earth | 2 | 2 (much higher since) |
| Darkness | 3 | 5 |
| Ice | 4 | 4 |
| Water | 3 | 3 |
| Air | 2 | 4 |

### Left out
- **Unassigned:** symmetric draw (every player draws) — minor.
- **Dropped:** stealing tied to conquered land (too specific), donate (too narrow), name purge (destroying every card with a chosen name; too narrow).

### Open
- **Countdown X** as a printed property, the opposite of Duration: the trace starts in Future, X counting down to Pending; Ice can freeze it, Fire runs it down, Earth pays it off. "delay" stays the verb for Ice making an existing trace resolve later (`PLAN.md` Track A item 101).
- **"Revealed" as a rules term** for Light's cards: `PLAN.md` Track A item 105.

---

## The Aether

### What the sections mean

**Pending** is the now: traces about to resolve. **Future** holds traces that wait. **Past** holds what resolved, with its lasting effects. A trace reaches Past only by resolving.

**A second battlefield.** The Future should matter as much as the board: every Element gains something from putting traces into it. Two common tools make that possible:
- **Countdown X** (`PLAN.md` Track A item 101): the trace starts in Future and resolves X later.
- **Several traces from one card** (item 102): "Afterwards" opens the next trace.

### Basic operations

- **Create.** A trace is created by activating an ability; casting a card is activating its Cast ability, which every Element does. Five dimensions:
  - where it lands: Pending or Future;
  - its source: a card in hand, Discard or Library; an own, Neutral or opposing permanent; another trace;
  - what it is: new, a copy of a trace, or a permanent becoming a trace;
  - how many: one, or several (item 102);
  - who controls it.

  Only the combinations that stand out became concepts.
- **Destroy.** In Pending or Future it's a counter. In Past it ends a lasting effect.
- **Move.** Between sections (speed up, delay, back from Past to Pending) and within one (swap).
- **See.** A trace is always observed, except a physical trace whose objects nobody observes (D172). Its content can be hidden or revealed.
- **Change.** A trace's targets, values, controller, Duration and Countdown, and whether it is frozen.

### Concepts and owners

| Element | Create | Destroy and move | See and change |
|---|---|---|---|
| **Light** | Activating a Neutral permanent's ability; flicker; prophecy; vigils | Counter | Reveals a trace's content and breaks Pretends on traces; making a trace Neutral (idea) |
| **Fire** | Pacts | Destroys traces in Past; speeds up any trace | Shorter Duration |
| **Metal** | Copying its own traces (with Water); timed machines | — | Strengthening a trace's values (proposed); formation pairs; merging traces |
| **Earth** | Spread over several traces (maybe) | Pays off its own Countdowns (installments, growing installments); rooted traces | — |
| **Darkness** | Hidden doom; traps | — | Hides a trace's content |
| **Ice** | Casting from its own Discard; stasis | Delay; replay; the dam | Freeze; longer Duration |
| **Water** | Copying its own traces (with Metal); dripping | The water cycle | — |
| **Air** | The swarm; several traces from one card (strongest) | Swapping traces | Shifting where an area effect lands; formations; payoffs for its traces in Future |
| **Every Element** | Countdown X; several traces from one card (Air strongest); traces that work while they wait; activated abilities on traces | Can't be countered (Earth strongest) | Formations (Air and Metal strongest); Pretend on a trace's content |

**Light — seeing the timeline.**
- **Activating a Neutral permanent's ability:** Light works with what belongs to no one.
- **Flicker:** a permanent becomes a trace, passes through Pending and returns, cleansed.
- **Prophecy:** an open prediction in Future that pays off if it comes true, so Light plays to make it true. *"If you have an allied creature with Power 4 or more, draw 2 cards. Countdown 2."*
- **Vigils:** laws in the Aether. A vigil works while it waits in Future and pays off when it resolves. *"Vigil of Peace. Countdown 4. While this trace is in Future, creatures can't attack Structures. When it resolves, draw 2 cards."* The opponent's dilemma: hurrying the vigil ends the law but gives Light the payoff sooner; destroying it costs a card.
- **Revealing:** shows a trace's true content and breaks Pretends on traces.
- **Counter:** the true counter, a judgement on a spell. *"Counter target trace."* Not public by default; an open variant may exist on cards.
- **Making a trace Neutral** (idea, waits on `PLAN.md` Track A item 122): could become a soft or partial counter, the mirror of Light making permanents Neutral. How much it stops depends on whether "you" is replaced at declaration; see the open list.

**Fire — spending the future now.**
- **Pacts:** power now, price later. *"Target creature gets +3 Power. Afterwards, Countdown 3: fell that creature."*
- **Destroying traces in Past:** ends lasting effects sooner, its own and the opponent's. Un-summoning a permanent is not a default of it.
- **Speeding up any trace:** runs a Countdown down. At its strongest: *"All traces in Future resolve now."* (user, 2026-12-17; holding traces back so they arrive together is Ice's, a delay).
- **Shorter Duration.**
- Fire destroys its own Discard cards as a cost (the Mind), but doesn't recast them; recasting is Ice's.

**Metal — machines in time.**
- **Copying its own traces** (shared with Water): a machine repeats its work.
- **Timed machines** (deck candidate): chained stages that build on each other. *"Put a Marsian Soldier into play. Afterwards, Countdown 1: fell a Marsian Soldier; if you do, put a Neptunian Veteran into play. Afterwards, Countdown 1: …"* The wording waits on item 102.
- **Strengthening a trace's values** (proposed).
- **Formation pairs:** see Formations below.
- **Merging traces** (user, 2026-12-15): parts assembled into more than their sum. Instead of strengthening each other while both wait, two traces combine into one. *"Spring. Countdown 3. Target creature gets +2 Power. You may combine this with a Gear trace. If combined, it gets +4 Power instead, and you may delay this by 2."* *"Gear. Countdown 2. Deal 2 damage to target creature. You may combine this with a Spring trace. If combined, deal 4 damage instead, and you may delay this by 2."* Needs a rule for what combining does to the two traces, close to `PLAN.md` Track A item 102.

**Earth — holding the present.**
- **Rooted traces:** its traces in Pending are hard to counter, delay or redirect. Every Element has "can't be countered"; Earth is strongest at it.
- **Paying off its own Countdowns:** Earth pays to bring its own traces from Future into the present sooner. Its strongest form are **installments**: a Countdown that doesn't count down by itself at all. Honest: the opponent sees what is coming and when it could arrive. *"Summon a 6/6 creature. Countdown 3. This Countdown doesn't count down. It gains '2 mana: remove a Countdown.'"*
- **Growing installments** (user, 2026-12-15): each turn a choice between growing and arriving. *"Summon a 1/1/6 creature. Countdown 2. This Countdown doesn't count down. At the start of your turn, choose one: the creature gets +X/+X/+0, where X is the Countdown; or remove a Countdown."* Growth is biggest early, and every turn of waiting gives the opponent time to answer.
- **Spread over several traces** (maybe): one effect split into parts.

**Darkness — the hidden timeline.**
- **Hiding a trace's content:** the trace itself stays observed; what it does isn't.
- **Hidden doom:** a trace in Future whose content nobody but Darkness knows.
- **Traps:** a trace in Future, usually hidden, that waits for a condition. It works only while it's in Future; when triggered, its Countdown becomes 0, so it resolves normally. Some have a fallback effect if they were never triggered by the time their Countdown ends. Since traps, summons into Shadow and hidden doom all wait hidden, the opponent can't tell them apart (`PLAN.md` Track A item 121; triggers on traces in Future: item 104). No trap counters for now; a trap is worse than the true counter, since it waits for its condition. Traps as a concept for every Element: maybe later.

**Ice — holding time.**
- **Casting from its own Discard,** with a Countdown (the Mind's recursion).
- **Delay:** an existing trace resolves later. Not only on spells: a creature can delay too (user's example). *"4!En, 2 mana: Delay target trace you control and target trace you don't control by 2."*
- **The dam** (user, 2026-12-16): a barrier in Future, which works like a battlefield moving toward now on its own, so blocking a trace's way is one way to deal with its position. *"Countdown 2. This Countdown doesn't count down. If a trace an opponent controls would move past this trace, it doesn't unless its controller pays its mana cost again."* "Moving past" means its Countdown would drop below this one's; traces already below it aren't held. Open: how the dam ends. A second card can hold back Ice's own traces instead, so they all arrive together in one big turn. "Past" and "between" in Future: `PLAN.md` Track A item 103.
- **Freeze:** a trace in Future stops counting down. Close to a counter, but a change, not a destroy. *"Target trace gains Countdown 1 and Frozen."*
- **Replay:** a trace in Past returns to Pending and resolves again.
- **Stasis:** a permanent becomes a trace held in Future, and returns exactly as it was.
- **Longer Duration:** the only Element that makes temporary effects last.
- No several-traces style of its own: it owns delay.

**Water — flow.**
- **Copying its own traces** (shared with Metal).
- **Dripping:** a trace that repeats itself, smaller. *"Target creature takes 1 damage, ignoring Armor. Copy this trace with Countdown 1; the copy targets the same creature."* As written, every copy copies itself again, so it drips until the target is gone; a card that should stop says so.
- **The water cycle:** a trace in Past returns to Future and comes again later. Nobody else sends a trace back into Future (Ice's replay sends one to Pending, to resolve at once). Water's Aether is cycles: dripping, copying its own traces, returning — always the same things again.

**Air — the Aether as space.** Fire and Ice see the Aether as a timeline; Air sees a space where it moves things around.
- **Swapping traces:** in Pending, or by swapping Countdowns.
- **Shifting where an area effect lands.**
- **The swarm:** many small, interchangeable traces. Air is strongest at several traces from one card (many "Afterwards"), and its payoffs count the traces it controls in Future (visible, answerable), not those created this turn (Storm). Deck idea in `element-identities.md`.
- **Formations:** see below.

**Every Element:**
- **Countdown X** and **several traces from one card:** everyone puts traces into Future, in its own style (Air strongest at several traces).
- **Traces that work while they wait:** an effect that holds while the trace is in Future and ends when it resolves, like "Afterwards" a tool for every Element, so each has a reason to keep traces in Future. Each Element gives it its own flavor (Light's vigils, Darkness's traps). Lasting effects in Past already exist; this is the same before resolving.
- **Activated abilities on traces:** open to everyone, in every section (Future, Past). The well was an example, first proposed for Water: *"Well. Countdown 4. While this trace is in Future: 1 mana: target creature you control removes 1 damage."* Fire's Past traces use the same thing. Which section an ability works in: `PLAN.md` Track A item 104.
- **Can't be countered:** a keyword for every Element, Earth strongest.
- **Formations.**
- **Pretend on a trace's content:** the Aether's main bluff — the trace is seen, but what it does may be false (Darkness makes the content unknown instead). Shared by every Element; Light breaks them.

### Formations

The structure of the Aether matters: which traces wait together, and where. Open to every Element; Air (arranging the timeline) and Metal (parts that work together) are strongest at it. Three kinds:
- **Pairs:** traces that strengthen each other while both wait.
- **Position:** a trace's neighbours in the order matter.
- **Patterns:** a set of Countdowns, up to a win condition ("If you control traces with Countdown 1, 2, 3, 4 and 5, you win the game.").

"Next to" and "between" in Future need a definition (`PLAN.md` Track A item 103).

**Air prototypes:**
- *Setup:* "Swap the Countdowns of two target traces you control. Draw a card."
- *Position:* "Deal 1 damage to target creature. If this trace is between two of your traces, deal 3 damage instead."
- *Pattern:* "Countdown 3. When this resolves, if you control traces in Future with Countdown 1 and Countdown 2, draw 2 cards."

**Metal prototypes** (using the trait property traces already have):
- *Gear:* "Target creature gets +1 Power. It gets +1 Power more for each other Gear trace you control."
- *Pair:* "Deal 2 damage to target creature. If you control a Spring trace, deal 4 damage instead." The Spring card names Gear the same way.

**The user's first pair (any Element):** Spell A — "Deal 3 damage to target creature. If a trace of Spell B is in Pending or Future, deal 5 damage instead. Countdown 2." Spell B — "Target creature gets +1 Power. If a trace of Spell A is in Pending or Future, it gets +2 Power instead." Also: "Gain control of target trace that is surrounded by two of your traces."

### Left out
- **A copy of a card in the Aether:** not a trace; copying cards is the Mind's.
- **Narrow ways to create traces:** too narrow to become concepts.
- **Light cleansing traces:** too narrow.
- **Water seeing in the Aether:** nothing beyond what every Element can do.

### Open
- **Countdown** is a property on Card and Trace; what it counts and a Countdown that doesn't count down by itself (Earth's installments): `PLAN.md` Track A item 101.
- **Frozen** is an ability of the trace; which zone an ability works in, and abilities on traces: Track A item 104.

---

## The Island

*In progress: create, destroy, move, see and change are done, except abilities (CH2).*

### Basic operations

- **Create:** summoning creatures, Structures, Items and Companions; copies; raising the dead. There are no tokens: an ability creates a permanent from a named card ("Create two Wooden Chevaliers").
- **Destroy:** taking permanents off the board. Damage and −Health are change, but are discussed here because they remove.
- **Move:** between hexes and between Slices.
- **See:** which hexes and Slices a Champion observes, and what is true about them.
- **Change:** values, abilities (to come), transforming, control and terrain.

**Gradients** list Elements from most to least efficient; "less efficient", not "weaker" — an Element at the end still has the concept, at a worse rate.

### Create

**Weenies** (small creatures, many at once):
- Fire (Ground creatures) and Light (Neutral, and small creatures of its own still to find) · Air (flyers) and Metal (a factory: one construct each turn) · Earth (Root creatures, which are powerful and get no steep discount even when small) and Water (special ones, such as Mimics) · Darkness and Ice.

**Fatties:** Earth and Darkness · Ice and Metal · Water and Fire · Light and Air.

**Sky creatures:** Air · Light, Fire and Darkness · Water · Ice · Metal and Earth.
**Root creatures:** Earth · Metal and Darkness (Metal's mines and tunnels) · Fire, Ice and Water · Light and Air.

**Neutral creatures**, small or big, are Light's.

**Temporary creatures**, by how long they stay:
- **Fire:** as long as its trace exists; it can burn the trace for a burst.
- **Air:** for a fixed time.
- **Water:** they return to the hand.
- Back to the trace: parked, see §For the Island pass.

**Copies of permanents:** Water (any, the opponent's too) and Metal (its own).

**Raising the dead:** as in the Remnants round (`element-identities.md`, "The dead" per Element).

**Transforming** is always change, never destroy and create, for your own permanents and the opponent's alike. A card may still destroy and then create (a fungify spell).

**Creating for the opponent:** Water; Darkness is also an option.

**Assembly:** Metal; the Remnants round's frame (a construct taking in parts of several Remnants) is one case of it.

**Summoning beyond the realm** (by default a Champion summons onto a bonded terrain in its own realm, D20; user, 2026-12-10): widening gives each Element a distinct feel through its own anchor. Every anchor can be seen and answered, so defense stays possible — "anywhere" is too strong. All options stay open; design sorts them out.
- **Light:** next to an ally (a Unit carrying its banner).
- **Darkness:** in its areas of darkness.
- **Water:** on water terrain — already on the map from the start (open list: Water's flood).
- **Fire:** on burning or scorched terrain — its creatures rise from the fires it set, often in enemy territory.
- **Earth:** next to its runes. A rune doubles as a hidden trap and a landing spot, carried out by a creature: *"Exhausting Rune. Item. Hidden. If this is unequipped and a creature not controlled by this Item's last controller enters its location, fully drain that creature and destroy this. This Item's last controller may summon Earth creatures within distance 1 of this."* The one hidden anchor, answered by stepping on it. Rules gap: a loose Item has no parent and no usable ability (`ancestry.md`), so runes need a parent while they lie on a hex — Items pass (`PLAN.md` Track C item 107).
- **Ice:** arriving late — anywhere, but the creature waits as a trace in Future (Countdown about 2) and everyone sees where it will land; or onto any location targeted by one of its own traces in Future, so a held spell becomes a landing spot. Needs work.
- **Air:** the gap the wind cleared — *"You may summon Air creatures into a hex an enemy creature was pushed out of this turn."* Air arrives exactly where it made room. (Next to its flyers was boring, a weaker Light.)
- **Remnants** as landing spots: a card option for Earth (fungi grow from them), not an anchor. Darkness (the dead rise) only if it gets the army of the dead (§Assign when needed): an Element that does nothing with Remnants doesn't land on them.
- **Left out:** any location a card in hand could target — the opponent can't know the hand, so it's close to "anywhere".
- **Narrowing** (design possibility): a strong card may be summoned only in certain places within the realm (a construct next to a factory, a big creature next to the Champion) — a price paid in position, not mana.
- **Metal:** from its machines — a Structure that launches, safe in the realm with a public range (*"Launch Tower. Structure. You may summon Metal creatures within distance 3 of this."*), and a construct that carries, moving and exposed (*"Steam Carrier. Construct 1/5/3. You may summon Metal creatures next to this."*). A construct creature stays Metal's anywhere (its parent is fixed at creation); only Structures follow the terrain.

**Structures:** postponed to a Structure brainstorm (`PLAN.md` Track C item 1).

**Items:** each Element already has its kind (`element-identities.md`); Metal is the most efficient.

**Companions:** every Element. They are for Leyline what planeswalkers are for Magic — iconic personalities that show up often, powerful and special, maybe with their own leveling between games (progression, later). Power level is decided case by case.

**Water and ice terrain:** cards that only work there are parasitic (Magic's Waterhome) and probably no fun. Effects that use water without depending on it, such as flooding a terrain, are fine. Water terrain is any terrain that can produce Water mana (as Camouflage reads it); Water's summoning anchor builds on it, and so would a flood (open list: Water's flood).

### Destroy

**No unconditional removal.** No Element gets "Destroy target creature", and there are no Wrath-style board wipes. Conditional destroy stays open to any Element when a card needs it (the condition may fit many Elements).

**Damage:**
- **Single target:** Metal only (lightning). Fire is fast and impatient, not precise.
- **Areas:** Fire hits an arbitrary area that may spread and grow worse over time. Earth and Air mirror each other exactly: each starts at a point and radiates outward, getting weaker; Earth hits the Ground and the Root, Air the Sky.

**Restricted mass removal:**
- **Metal:** chain lightning, which needs the creatures to stand in a formation.
- **Ice** (blizzard freeze), **Darkness** (mass sleep) and **Water** (miasma, poison) only set up.
- **Light:** mass freeing is an option, not a decision.

**Stopping a creature** (three neighbours):
- **Earth — turn to stone:** it can't change at all, which protects as much as it stops.
- **Darkness — sleep:** it can't act.
- **Ice — freeze:** it can't act; damage shatters it, and it is destroyed.

**Taking control:**
- **Light — free:** the creature becomes Neutral and allied with Light's controller (a card may set a condition, such as the creature being damaged). See §Change, Control.
- **Fire — possession:** temporary and aimed; Fire borrows the creature for a turn.
- **Water — lure:** the creature becomes Neutral and walks where Water wants, then returns (§Move, Luring).
- **Air — exchange:** a creature for a creature, nothing created.
- Darkness gives up domination and keeps sever.

**Other targeted removal:**
- **Darkness:** assassins (removal through creatures), the asymmetric edict ("Target opponent fells a creature"), sleep.
- **Water — poison:** *"Target creature gains Poison 1."* Poison X: at the end of each turn, the creature takes X damage, ignoring Armor. It stacks, and the damage can be healed.
- **Air — strangle:** *"Whenever target creature spends Energy, it takes that much damage."* It works like drain.
- **Fire — aging (questionable, user 2026-12-05):** a one-shot loss of Health: *"Target creature ages: it gets −3 Health."* Fire doesn't need it, and a creature that aged once could age on, which is a slow concept; find it a better home (open list).
- **Light — only the guilty** (user, 2026-12-17): freeing is Light's usual removal; it kills only a creature that earned it, and only after the deed. **Judgement** is its strongest answer to a creature: *"Judgement. Quick. Fell target creature that attacked this turn."* The opponent can avoid it by not attacking, and a creature that wins without attacking is safe. Other cards may judge other deeds: hiding, or lying (Pretend). **Penance** sentences the creature to a duty instead: *"Penance. Quick. Target creature that attacked this turn becomes Neutral and guards the permanent it attacked."* Unlike a freed creature it's no ally, it only does its duty (the Behavior: `PLAN.md` Track A item 115).
- **Light — the symmetric edict:** *"Each player fells an own or allied creature."* Light can pay with a cheap Neutral ally (§Light's recurring themes, Allies).

| Element | Targeted removal |
|---|---|
| Light | free; Judgement; Penance |
| Fire | area damage (it can be a single hex); possession; aging (questionable) |
| Metal | damage |
| Earth | turn to stone |
| Darkness | assassins; sleep; asymmetric edict |
| Ice | freeze and shatter |
| Water | poison; lure |
| Air | strangle; exchange; Airbend; bounce |

**Bounce** (back to its controller's hand): Air bounces enemies; Water shares the ground through its own creatures returning to the hand.

**Structures:**
- **Damage:** Fire (its area burns buildings) and Earth (quakes, strongest). Metal's lightning hits creatures only, for now; Air's storms hit what flies.
- **Sleep:** Darkness stops Structures with sleep — they come with people who work them (the sleeping-beauty castle). Metal, which can make machines dysfunctional, is the next candidate if this needs extending.
- Thin on purpose; monitor once we have experience with Structures.

**Items:**
- **Water — corrode:** the Item is destroyed.
- **Air — disarm:** the Item falls off and lands on the hex.
- Needs another pass once we have experience with Items.

**Remnants:** decided in the Remnants round. Fire cremates; Air carries them out of reach; Ice keeps them on ice; Earth and Water consume them for their own cards.

**Felling your own as a cost:** Fire uses Remnants and traces (the pyre; burning a temporary creature's trace). Felling living creatures goes to **Metal** (scrapping a construct for parts) and **Earth** (returning a creature to the earth); the flavours differ, so the specifics come with card design.

**Temporary removal:** a permanent becomes a trace in Future with a Countdown and returns when it ends — every permanent is always somewhere in Leyline, so there is no limbo. **Air** (Airbend) uses a short Countdown (0–2, depending on how it is counted); **Ice** (stasis, §The Aether) any length. Whether Ice stays fun to play against is assessed in playtests, not in this pass. Light's flicker is a reset, not removal.

### Move

**Further and faster** (your own creatures; +Energy is change):
- **One-shot free Moves:** *"Target creature gains '0 Energy: Move. Then destroy this ability.' three times."* Only Fire and Air (the earlier gradient, Fire and Air · Light · Water and Darkness · Metal, Earth and Ice, is benched: teleport does something comparable for Light).
- **Ignoring Move surcharges:** Earth. Flyers aren't bothered by surcharges in the first place.
- **Granting a Move ability:** whatever fits what is granted — flying fits Air, Subterranean fits Earth.
- The Move base cost of 1 Energy makes cheaper movement hard to express: `PLAN.md` Track A item 67.

**Teleport** (moving without crossing the hexes between): **Light** in the Ground and the Sky, seen by everyone, to a terrain next to an ally; **Darkness** in the Root, hidden by the Root itself. Light is the stronger. Air moves the honest way.

**Pushing enemies:** Air (Gust, Blast), then Water (waves).

**Air's relocation as power** (user, 2026-12-06): Fire kills; Air displaces, fast and cheap. No special collision rule: displacement turns into damage through what the board already offers — the Island's edge (a creature that falls off is destroyed, `PLAN.md` Track A item 113), terrain that hurts a unit entering it, creatures that strike an enemy entering their location (not mainly Air's), and Air's own fighters, toward which it pushes enemies. **Gathering damage** (see Health+ and healing) is a deck theme: deal a little damage to many creatures, then gather it to fell a few.

**Luring** (user, 2026-12-17): Water doesn't pull, it makes the enemy walk where Water wants — for example into one poison hit. The creature becomes Neutral with a Behavior that walks it there, so nobody has to steer it:
*"Lure target creature to target terrain. (It becomes Neutral and moves toward that terrain. When it gets there, it's drained and returns to its controller. It also returns at the end of its controller's next turn.)"*
It arrives drained, so it does nothing on the turn it comes back. The Behavior needs an exact definition, including whether it only moves or also fights on the way (`PLAN.md` Track A item 115). A lured creature isn't an ally: ally would be a Behavior of its own (item 112).
**Fallback,** if the Neutral version doesn't work — the same Lure by activating the enemy's own Move abilities (D174):
*"Lure target creature to target terrain. (Its controller may not activate its activated abilities. You may use its Move abilities; each must end closer to that terrain. It loses Lure after the third Move, when it's attacked, or at end of its controller's turn.)"*
The lurer casts it on their own turn and walks the creature in the opponent's Action phase. Strictly better than drain, which is accepted. **A moth to a light** is an unused reading for Light worth coming back to.

**Activating an opponent's permanent's abilities** is open to every Element, except Move abilities (Water's Lure, in its fallback form) and Neutral permanents' abilities (Light).

**Between Slices:** only Flying and Subterranean for now; more abilities if we miss them.

**Many at once:** a card option within each Element's own move tools (Water's Current, Air's Blast, Metal's magnetism), with no owner of its own.

**Making entry harder or impossible** (shaping the world so enemies move where you want):
- **Fire, Earth and Water** shape the terrain: burning ground, mire and Quicksand, flooding. Impossible to enter is the extreme case (one way to model it: a Slice's capacity of 0, which hits both sides).
- **Metal** steers through Structures (walls, gates), not the soil; a blocking wall needs its own static ability, since Structures don't stop movement by default. **Earth** does both.
- **Darkness** may get a share if it needs one (moving in the dark is harder), not pushed.
- **Wall creatures** have no owner; Metal and Earth will likely be strong there.
- Supports Earth's siege deck (`element-identities.md`): the enemy must cross Earth's land.

**Relocating Structures:** **Air**, typically a short distance (*"Relocate target Structure up to 2 hexes"*). A Structure's parent is the terrain it stands on, so landing on your own bonded terrain makes it yours, and on unbonded terrain Neutral.

**Siege engines** are Items, carried by a creature (equip restricted to strong creatures, or an equip surcharge).

**Magnetism:** Metal pushes and pulls its own Units, bringing them into formation (*"Pull each Unit you control within 3 one hex toward this."*). Reaching enemies that carry Items is a card option.

**Changing how movement works** (user, 2026-12-10): abilities that move things or change the rules of movement on part of the board — a general concept every Element may use; not every Element needs one now, and some stay blank.
- **In use:** Air's push (the most versatile; nothing more for Air for now), Metal's magnetism, Water's Lure, Light's teleport, Ice's slippery ice sheets (open list: Ice's shatter chain and ice sheets), Earth's Quicksand and the Rift (`PLAN.md` Track A item 119; not for the prototype).
- **Fire (to design properly):** burning ground that can't be entered, and whoever stands in it must flee. Hard in the details (a creature surrounded by fire, flyers); open list.
- **Blank for now:** Earth (beyond Quicksand and the Rift) and Darkness. Considered and not convincing: Earth's gravity well (pulls every Ground creature toward a point) and Darkness's hold (its areas easy to enter, hard to leave). Darkness won't get randomness here.
- **Unused ideas:** Metal's **rails** (*"Rail. Structure. Constructs moving along connected Rails pay no Energy."* — its theme is full); Water's **currents** (*"River's Pull. Target terrain flows toward target adjacent terrain for 3 turns. At the start of each turn, creatures in it move one hex that way."*); Air's wind (moving with it free, against it double) is close to currents.

### See

**Seeing in the Root** (by default a Champion observes a Root hex only through its own permanent in the Root within 1, D67). Two ways:
- **Night vision — asymmetric:** your own permanents see further in the Root. Earth · Metal and Darkness (the Root gradient). *"This creature observes 2 hexes in the Root instead of 1."*
- **Bringing light — symmetric:** the place changes for every Champion, the opponent included; anyone with a permanent nearby in the Root sees further there. Light, then Fire. *"In the Root within 1 of this, permanents are observed from 2 hexes instead of 1."*
- The exact mechanics come with card design.

**Hiding and deceit.** Hiding: the opponent knows it doesn't know. Deceit: the opponent believes something false (Pretend, Mimic).
- **Light — Crowd** (user, 2026-12-13): hiding in plain sight, a restricted Mimic. *"Crowd. Each creature in the same location as this, and each trace that targets this location, gains Mimic Crowd."* Everyone sees the crowd; hidden are what enters it (a creature summoned into the location) and which member a trace on the location changes. Creatures the opponent already observed stay known, since observing a permanent identifies it (`asymmetric-information.md` §Certain properties); a crowd that shuffles is `PLAN.md` Track D item 120. A member that leaves the location loses the Mimic. A crowd is at most 3 (Slice capacity): a keyword for a few cards, weaker than a Mimic and hard to abuse, and it fits Light's closeness to allies. Other Light forms of hiding or deceit were all too narrow or too complicated: idealized form, sealed verdict, glare, shadows, out of the sun, refraction, showing strength, oaths, spotlight.
- **Fire:** hidden one-shot abilities, spent once and gone. A Mimic on a creature's Summon trace is an exception (`element-identities.md`). Option: smoke, a short-lived hidden area.
- **Metal:** traps, hidden on a hex and set off by entering. Option: dummies, constructs that look like Units. Hidden modules: `PLAN.md` Track C item 108.
- **Earth:** strongest in the Root; runes, possibly hidden. No deceit: Earth is honest.
- **Darkness:** areas of darkness, hidden traces, hidden marks, a hidden army, uncounted dead; lasting hidden abilities (like its Tomes). No deceit, by identity.
- **Ice:** hides that something changed — its effects carry a cheap *Pretend: no effect*, so the board looks unchanged while it isn't. Snowfall that freezes the opponent's view: `PLAN.md` Track D item 109.
- **Water:** Mimics, strongest (look-alike spirits); strongest at Pretend. Hiding under the surface isn't needed: its biters can look harmless instead.
- **Air:** the mirage — a real creature and its illusions appear together, and the opponent doesn't know which is real. Fog left out: shared by Air and Water.
- **Invisible creatures:** Air — they move freely, and air elementals and ghosts are near-invisible. The invisible assassin is a Darkness–Air card: the assassin is Darkness, the invisibility Air.
- **Every Element:** Pretend; hidden abilities on permanents (Fire and Darkness lead; look at them in card design); Camouflage.

**Camouflage** (keyword, every Element): *"While on a terrain that produces this creature's Element's mana, opponents don't observe it."* It ends when its hex is attacked, when an enemy enters its hex, or when it acts (D118's three cases).

**Decoys** are in the prototype scope: a real permanent with a Mimic face. Only a pretended location is out (`PLAN.md` Track D item 75).

**Revealing:** Light strongest at everything, Fire second through fire and light; each Element can find its own kind of hiding (Metal finds traps). Breaking Mimics is Light's alone.

**Scouts that see through hiding and Mimics** wherever they go, for their controller only (unlike Light's reveals, which everyone sees): Darkness owns the spy; Air is second, with fast scouts that get there.

**Left out:** playing dead (a creature that looks like a Remnant): interesting but narrow, see `idea-backlog.md`. Other Mimic variants are too small to be concepts.

### Light's recurring themes

- **Allies:** Light profits from having Neutral allies instead of creatures of its own, and its cards are always worded so that they reflect this (user, 2026-12-17). "Ally" covers your own permanents and the Neutral ones friendly to you (`PLAN.md` Track A item 112). Its Neutral creatures are the strong core.
  - **Benefits, conditions and payments say "ally"** where another Element's card says "you control", so a Neutral ally counts as much as an own creature: *"Allies in this area get +1 Health."* *"Each player fells an own or allied creature."*
  - **Limits and burdens say "control",** so Neutral allies don't count: *"Each player can't control more than four creatures."*
- **Closeness to an ally:** Light gains something or can do something near an ally — it summons next to a Unit, teleports next to an ally, and buffs and heals allies in an area around a source. Light shows up not by hiding but by appearing beside its allies. Also in combat (user, 2026-12-13): Light's creatures fight better with an ally close, for example flanking — *"This has +1 Power while attacking a creature that an ally of yours is also next to."*
- **The lawgiver** (user, 2026-12-07): Light sets public rules that bind everyone alike and builds its deck so they hurt the opponent more — it looks fair, it isn't. *"Law of Peace. Structure. Creatures can't attack Structures."* *"Curfew. Structure. Abilities cost 1 more Energy during their controller's opponent's turn."* *"Edict of Measure. Structure. Each player can't control more than four creatures."* Every resource and action can be the subject of a law (a law against Hidden permanents turns Light's public stance against Darkness); laws are Structures, so they can be answered. The symmetric edict is the first law of this kind.

### Change (in progress)

**Values** — Power, Health, Energy and Energy costs, for own permanents and against enemies. Done: Energy, Power, damage, Health. Transforming, control and terrain are done too (below); abilities (CH2) are still to come. Structures can be sources as well as recipients (the Lighthouse below).

**Patterns per Element:** Light buffs allies in an area; Fire is big and never lasting; Metal works through Items (weapons, armor) and constructs; Earth grows from within, always Power and Health together; Darkness feeds on others and weakens enemies; Ice rewards stillness; Water buffs through potions; Air never creates strength, it only moves it.

**Energy:**
- **Light:** allies in an area gain Energy, only while there; sources are banners, creatures or Structures. *"Engaging Lighthouse. Structure. At the start of your turn, choose a Beam starting at this. All allies in that Beam gain 2 Energy this turn."* Ally: `PLAN.md` Track A item 112; the Beam: item 110.
- **Fire:** a burst of Energy, usually Slow (so on its own turn, without a "during your turn" clause), the payback (drain next turn) optional. Lifts commit. No cost reduction (it overspends), nothing against enemies.
- **Metal:** lasting Energy only for constructs and Structures (heavy metal doesn't make the living faster). **Conductor:** *"Conductor. (This may pay Energy costs with the Energy of adjacent permanents you control that have Conductor.)"* *"Tesla Coil. Structure. Energy 1. Conductor. 3En: deal 2 damage to target creature within distance 2."* A combo deck: a costly conductor Structure powered by the creatures gathered around it. **Accumulation:** a battery that stores unspent Energy for later.
- **Earth:** terrain surcharges (mire, Quicksand), its own creatures ignore surcharges (Move), **entangling roots** make an enemy's physical actions cost more. **Gravity:** it debuffs Power and Energy together.
- **Darkness:** **Tireless X** — recharge X at the start of the opposing Champion's turn (not Neutral turns: those happen every round, and Tireless would make players act in all of them). **Sleep** drains all Energy; whether it wakes when attacked or lasts longer is card design.
- **Ice:** **Chilled X** (working name, `PLAN.md` Track A item 39; user, 2026-12-17): Chilled accumulates. At the start of its controller's turn, in Refresh: if X is at least the creature's Energy, it **shatters**: it falls and leaves a Remnant. Otherwise X falls by 1, and its recharge removes all drain except X (the new X). At the end of that turn, a shattered creature's Remnant becomes a **wight** under the control of the opponent of its previous controller (`element-identities.md` Ice, the dead). Refresh has no priority, so the victim answers during Ice's turn, and has its own turn to deal with the Remnant. Lowering a creature's Energy pushes it toward shattering. Open: what happens when a Neutral creature shatters, since it has no opponent. Joins cold, freezing and shattering into one mechanic. **Stillness:** rewards for not having moved since your last turn — *"Ice Giant. 4/4/4. +2 Power while it hasn't moved since your last turn."* *"Ice Mage. 2/2/6. 3!En: deal 2 damage to target creature with 3 or less Energy left; 3 instead if Ice Mage hasn't moved this turn."* Chilled sets up the Mage. No saving Energy for a burst: a big release isn't icy.
- **Water:** the **sting** — drains close by. *"Jellyfish. Creature 1/2/4. 2En: drain 2 of target creature within distance 1."* *"Paralytic Sting. Spell. Drain 2 of target creature within distance 3 of your realm."* Lasting drain through **poison**; **rust** jams. Its own creatures are buffed through potions (Power and Health below).
- **Air:** lifts commit in general and makes abilities cheaper in general, both priced accordingly (possibly limited to non-combat abilities); moves Energy between creatures.
- **Short drain:** Darkness all at once (sleep), Ice building up (Chilled), Water close by (sting). **Jamming** (abilities cost more for a while): Earth's roots, Metal's chains, Water's rust.
- **Cost marks:** they form an order (D176). Effects that impose marks on enemies need another look.

**Power:**
- **Buffs:** Light in an area; Fire big, for this turn; Metal weapons; Earth growth with Health, and **charge** — more Power after moving, heavy creatures hit harder at speed (the rhino); Ice stillness; Water potions; Air moves it.
- **Debuffs:** Darkness weakens, also as an aura of dread around a source — the mirror of Light's area (Light against Darkness: two armies with opposite strategies); Earth's gravity; Water's weakening poison.

**Theft:** Darkness takes and keeps — Health (lifelink, the vampire), Power (the shadow's touch), Energy (the nightmare that feeds on sleepers); thieves are Darkness. Air shares theft its own way: the **swap** exchanges the same value (*"Exchange the Power of target creature and this creature."*); the **swindle** trades two different values unfairly (takes 1 Power, leaves 1 Energy). Neither creates anything.

**Damage and −Health:** damage as in Destroy (Metal single target, Fire area, Earth and Air radiating). Fire's aging (questionable, see Destroy), Water's poison. Darkness's areas do both, depending on the card: −Health while inside (a curse) or damage over time (rot).

**Health+ and healing:**
- **Healers:** Light through magic, healing allies near a source. Water through drinks — potions and springs. Earth through food — slow and nourishing, feeding lasting growth (eating makes a creature bigger); drinks are Water and food is Earth, while plants and animals belong to every Element. Metal through medicine — it heals completely, but the patient has to rest: *"Field Surgeon. Creature 1/3/5. 2En: remove all damage from target creature you control within distance 1. Drain it fully."*
- **Water's potions** are a general Water ability, open to all kinds of buffs unless one contradicts the Element: Water developed few buffing spells because its potions are among the most potent Items. Examples: *"Healing Draught. Item. Drink (0En, fell this): the creature holding it removes 3 damage."*; *"Healing Spring. Structure. At the start of your turn, each creature you control in this hex removes 2 damage."* Earth's food: *"Harvest Bread. Item. Eat (1En, fell this): the creature holding it gets +1 Power and +1 Health, lasting."*
- **Metal's armor** prevents damage (keyword Armor). Earth's growth, Darkness's lifelink.
- **Air moves damage** instead of removing it: own to own (triage) and enemy to enemy (gathering spread damage onto one enemy until it falls — a combo with Fire's area damage) are normal; own to enemy, healing and injuring at once, is rare and expensive. To be tried.
- **Fire:** no Health buffs and no healing — Health is what it burns; adrenaline is Haste. A gap on purpose.
- **Light's area** does both, depending on the card, like Darkness's: +Health while inside (a creature carried by it falls when it leaves or is pushed out) or healing.

**Preservation (Ice):** cold stops every change. A preserved creature can't be transformed and its values can't change — buffs and debuffs alike. *"Preserve. Until your next turn, target creature can't be transformed and its values can't change."* Ice is the counter to transformation and change: it keeps an enemy from being pumped and its own creatures from being shrunk or turned into a frog.

**Transforming** (user, 2026-12-07) — three forms, by what happens to the object:
- **Transformation:** the object is replaced by another of the same type from a different card. **Water** is the main owner: the harmless form (the witch's brew, *"Target creature becomes a 1/1 Frog."*) and becoming a copy (*"This becomes a copy of target creature within distance 2."*). Not Water's alone: **Fire's** big temporary form (*"Target creature you control becomes a 6/6 Fire Demon this turn."*) and **Air's** swap (*"Two target creatures exchange forms until your next turn."*). Water in the Mind and the Aether: open list.
- **Evolution:** the object turns into another form of the same thing. Every Element, each with its own trigger: Metal by paying, often at a Structure (*"Clockwork Squire. Construct 2/2/2. 4En: this becomes a Clockwork Knight."*), Earth by time, Fire in battle. Creatures and Structures (Watchtower → Fortress); Champions and Companions evolve only between matches.
- **Shifting** (working name, terminology item): forms that depend on a condition — the werewolf at night, the tide creature on water terrain. Technically evolution; every Element.
- **Change:** the same object gains a property or ability — the values above, abilities (CH2), Ice's preservation. Structure repair (Health+): **Metal**.

**Type changes** (Island only, in the same three forms):
- **Man lands:** every Element. **Earth** has spells that turn any bonded terrain into a creature. Terrain isn't a permanent, so a terrain that becomes a creature leaves a hole: `PLAN.md` Track A item 114.
- **Structure ↔ creature:** **Metal**, through machines with several modes — switching mode is evolution across types (*"Siege Engine. Creature 2/4/3. 2En: this becomes a Structure (Cannon: 3En, deal 3 damage within distance 3). 2En: this becomes a creature again."*). Open to other Elements; whether it's shared depends on the Structure cycles. A generic "animate target Structure" has no owner.
- **Item ↔ creature:** every Element — the Djinn and its lamp, the dancing sword, the phoenix and its egg.
- **Left out:** creature → Structure (the statue) is decided with turning to stone (open list); creature → terrain and creature → Companion (knighting) are too narrow; Structure ↔ terrain belongs to terrain (CH5); Remnant → creature is raising the dead (Create).

**Control** (user, 2026-12-08) — who takes what, across the zones:
- **Freeing, three ways** (the creature becomes Neutral; the exact behaviors are Neutral agendas, `PLAN.md` Track A item 115):
  - **Light** frees and wins a friend: allied with Light's controller (item 112).
  - **Darkness** severs and sows revenge: Aggressive toward its previous controller, for good. It isn't Darkness's ally and leaves Darkness alone — the enemy of my enemy.
  - **Fire's Frenzy** frees for a moment: Neutral until the start of its previous controller's next turn, so it runs wild in at least one Neutral turn (they always happen, D56), Aggressive toward the closest permanent, whoever it belongs to. *"Frenzy. Target creature becomes Neutral until the start of its previous controller's next turn. It is Aggressive toward the closest permanent."* Cast on your own creature, it stays Neutral through the opponent's turn and acts in two Neutral turns. Preferred later (user): a chain — "Target creature becomes Neutral. Afterwards, at the end of the next Neutral turn: it returns to its controller." — once items 102 and 116 allow it; destroying the return trace would keep it Neutral. Fire places it so the closest target is the right one, but it can backfire — Fire doesn't pick sides. A neutral creature attacking its old controller needs no special rule (a forced attack, Taunt or Provoke, would).
- **Taking:**
  - **Fire** possesses (user, 2026-12-16): it borrows a creature for a turn, aimed — now or never. *"You control target creature this turn. It gains Haste."* It combines with Fire's felling (borrow, attack, then fell it for mana). Frenzy is Fire's wild form of the same: Fire then borrows either aimed or wild.
  - **Air** **exchanges control** — the swap again, creating nothing: *"Exchange control of target creature you control and target creature within distance 2."*
  - **Water** lures (§Move, Luring): the creature becomes Neutral and walks to the terrain Water chose, then returns to its controller. Water takes no control.
  - **Darkness** takes no creatures: fear doesn't hold a mind, so it gave up domination.
  - Other theft (equipped Items, cards, traces, control magic) has no owner yet: §Assign when needed.
- **Restoring:** **Light** returns a permanent to its owner, ending a lure, an exchange or a theft — order restored, like the lawgiver. *"Target permanent returns to its owner's control."*
- **Earth** gets its share through terrain: a Structure belongs to whoever has bonded the terrain under it (CH5). **Metal** gets nothing (Structures follow the terrain, constructs alone are too narrow); **Ice** gets nothing (keeping control under preservation is too narrow). Giving away stays dropped, as in the Mind.

**Terrain and mana** (user, 2026-12-09):
- **Burning (Fire):** a scorched terrain produces no mana for a given number of turns, then grows back by itself (the timer running out, not something Fire does). *Scorched X* is a keyword with a number that counts down like Burning (user, 2026-12-14). A scorched terrain still connects its network — mana from terrain behind it keeps flowing and the bond stays; only its own mana stops. It hits whoever controls the terrain, Fire included. A desert (a terrain kind that produces nothing, or only every other turn) only if we need it.
- **Wildfire (Fire, evergreen; user 2026-12-14):** Fire's fire walks across the map as a front. *Burning X* is a keyword on a terrain: each Unit there is dealt 1 damage at the beginning of its controller's turn; once per round X drops by 1, and at Burning 1 the keyword goes and the terrain is scorched. These triggers need no choice, so they happen whoever controls the terrain. *Spreading* is the caster's trace in Future, which comes back each turn and picks the next terrain: an ability granted to the terrain would be the terrain's controller's (D174), who would steer the fire away. Only the head spreads, so the fire is a front with a cooling tail, not a blaze that doubles each turn. *"Wildfire. Target terrain gains Burning 3. Afterwards, Countdown 1: a terrain next to the last one this burned gains Burning 3. Repeat twice."* The fire stops by itself: the trace has a fixed number of steps, and each terrain burns out and then grows back; the opponent can stop the front early by answering the trace. A trace that walks is one way to spread fire, not the only one (user, 2026-12-14); another is a lasting trace in Past whose ability spreads it for mana — *"4 mana: Target terrain gains Burning 3. 2 mana: Target terrain next to a terrain with Burning gains Burning 3. Activate only while this trace is in Past."* (traces' activated abilities: `PLAN.md` Track A item 104). The scorched ground behind the front is Fire's: it summons there (§Create) and the opponent's mana stops there (above). Details open.
- **Earthquakes (Earth):** *"Rift. Exchange target terrain in your realm with an adjacent terrain. Permanents on them move with them."* It reshapes the network — a distant terrain moves into connection, an enemy's path is cut, an enemy standing there is dragged along. Terrain doesn't move today: `PLAN.md` Track A item 119.
- **Ice** drops the knot: freezing ground that pauses bonds would be mana denial on top of Ice's control. Ice sheets: open list (Ice's shatter chain and ice sheets).
- **Water:** water terrain is any terrain that can produce Water mana; Water summons on it; a flood is an option (open list: Water's flood).
- **Obstacles** stay open to every Element (open list). Structure ↔ terrain is dropped. Light, Darkness, Metal and Air have no share in terrain — fine (Air is free of the network).

**Mana generation** — Earth the strongest, not the only one:
- **More bonds** (an extra bond per turn, bonding further away): **Earth**, its core. Earth wants a large realm and fast mana, so no richer terrain for Earth.
- **Mana elves:** **Earth** — a creature next to an unbonded terrain bonds itself with it and is part of the network as long as it stands there. **Light's** version is the standard-bearer that plants a banner and claims the land for its lord.
- **Richer terrain:** **Fire** only, burning out — *"Kindled Ground. Target terrain you control produces 1 additional Fire mana. After it has produced mana three times, it's scorched for 3 turns."*
- **Rituals:** split. **Air** has the pure spell, more mana than it costs for this turn only — the discount in another form, feeding the swarm (*"Tailwind. Costs 1. Add 3 mana. Spend it only this turn."*). **Fire** pays with something it burns (*"Immolate. Fell a creature you control: add mana equal to its Power."*; *"Discard a card: add 2 Fire mana."*).
- **Mana Structures:** **Metal**, the machine that produces (*"Generator. Structure. 2!En: add 1 Metal mana."*).
- **Mana Items:** every Element — the weakest form (*"Mana Crystal. Item. Equipped creature has 5!En: add 1 mana of any Element."*).
- **The battery** (unused mana stored for later turns): **Ice** — mana frozen now, thawed when needed (*"Frost Cache. Structure. At the start of your turn, you may store any mana left from your last turn here as ice. 1En: release all stored mana."*). The idea backlog's Water Energy Pool had the flavor, but the mechanic is Ice's.
- **Conversion** (mana of one Element into another): no owner yet (§Assign when needed).
- **Discounts:** **Air** (Mind pass).
- **Darkness** has none. Thought (user): a ritual paid in blood (Health or a felled creature) would give it one, and then every Element would have some mana ability.

---

## For the Island pass

- **Back to the trace (parked, decide later):** a temporary creature that returns to the Aether instead of the hand, and comes back by itself. *"2/3/7. On the Island: Haste; at end of turn, return this to the Aether. In the Aether: Countdown 4."* Unlike Water's back-to-hand creatures it needs no recast, and while away it sits on the Aether battlefield (the opponent can counter, freeze or delay it); each return is a new permanent, so it comes back without its damage. Owner open: **Light** (it owns flicker; the user leans this way, since coming and going is change, which Ice detests) or **Ice** (stasis in Future on a rhythm). Darkness was rejected: it doesn't own Future, and hiding the trace adds nothing when everyone saw the creature leave. Also a test case for `PLAN.md` Track A item 104 (Haste works on the Island, Countdown in the Aether).
- **Jamming machines (open, owner undecided):** making an opponent's machines work badly instead of destroying them — their activated abilities cost more Energy for a while. *"Target Structure's activated abilities cost 1 more Energy until your next turn."* An important concept (user, 2026-12-03). Metal is a candidate (it can make machines dysfunctional, and jamming mirrors its own Conductor circuits); check whether it fits another Element better.
- **Recharge (open, distribute at the end):** a spell that recharges a creature, so one that already acted can act again — strongest on the opponent's turn. *"Quick. Recharge 2 target creature."* Water was the first candidate but buffs through potions instead; decide whether and where to put it when looking at what every Element got.
- **Draining walls (open):** a Structure that drains whoever stands next to it or passes it — the Structure form of the terrain surcharge. Metal makes entry harder through Structures, so it is a candidate.
- **Imposing cost marks on enemies (open):** effects that change how an enemy pays (its next ability becomes commit or exhaust; it can't repeat an ability) — the marks themselves form an order (D176); this lever needs another look.
- **Neutral traces (waits on `PLAN.md` Track A item 122; not needed now):** two Light ideas that may become available once the item is resolved. Neutral vigils: laws that belong to nobody, the Aether version of "laws only the opponent obeys". Release: *"Target trace becomes Neutral."*, a soft or partial counter.
- **CH2, granting and removing abilities (open):** too early — it needs a list of keywords first.
- **Keywords without a home (open):** keywords that came up with no Element yet. Untargetable — *"This can't be the target of your opponents' abilities."* (Magic's hexproof); a name is open (Shroud was a candidate for Shadow). A Light form came up: only while next to an ally (2026-12-13).
- **Aging (open, needs a better home):** taken from Fire as questionable — Fire doesn't need it, and aging that goes on is slow, not Fire. Find the Element it fits.
- **Mechanics that translate the board (options, not adopted):** like Earth's charge, using what a hex map offers. Kept as options; none looked fun enough to adopt right away (user, 2026-12-10). Ideas: flanking (Light, adopted 2026-12-13: §Light's recurring themes), phalanx (Metal: more Health per adjacent creature of yours), surrounded (Darkness: weaker or can't move with enemies on several sides), high ground (Air: attacking across Slices), deep raid (Fire: stronger the further from its own realm).
- **Turning to stone in Change (open):** Earth's stopping read as a full drain plus can't be damaged (user, 2026-12-05) — on an enemy it buys time and lets slow creatures catch up; on its own creature it protects. Write it into Change next to sleep and Chilled.
- **Ice's shatter chain and ice sheets (ideas):** shattering as a chain reaction (a shattering creature damages or chills its neighbours, so Chilled becomes a combo built toward, not just slow attrition); ice sheets on the map that creatures slide on (stillness on the land; touches CH5, terrain). Proposal (Claude, 2026-12-09): *"Ice Sheet. Target terrain is icy for 2 turns. A creature that enters an icy terrain slides on: it moves one more hex in the same direction, without paying, until it reaches a terrain that isn't icy or can't move on."* Ice moves nothing itself, it takes away the ground's grip; combined with Air's pushes and the Island's edge (`PLAN.md` Track A item 113), an enemy slides off the map. "Can't move on" must cover a full hex, the edge and blockers.
- **Sharpening Water (ideas):** patterns across zones (user, 2026-12-06): poison (Island poison; Mind soft junk and meddling; possibly the Aether — a trace that hurts its controller while it sits there, next to dripping); copying (Island and Aether); Lure. A Mimic for spells: look-alike cards that all read "Draw a card" with a Countdown of about 4, each hiding its own main effect (like the masks, `PLAN.md` Track C item 107). Stealing cards, acting on the opponent's traces, conversion, erasing the Discard and transformation in the Mind and the Aether left Water (§Assign when needed). Water keeps soft junk and mill (user, 2026-12-17); whether Air keeps its share of mill is checked with Air.
- **Water's flood (option, user 2026-12-17):** Water summons on water terrain (§Summoning beyond the realm); water terrain is any terrain that can produce Water mana (as Camouflage reads it). Unlike every other anchor, Water's is on the map from the start and needs no setup, so Water's creatures stand in its own part of the map from the first turn; playtests show whether that is enough. If it isn't, a flood that does something of its own — the current: *"Flood 2. (Target terrain is water terrain for 2 turns. At the start of each turn, each creature there without Water moves 1 hex in a direction you choose now.)"* A flood adds Water mana to the terrain's own (not instead: color denial would be mana denial again, which is Fire's burning). Hiding on water needs nothing of Water's own: Camouflage covers it for every Element.
- **Obstacles for every Element (open, brainstorm):** making entry harder or impossible stays open to all Elements, each with its own flavorful obstacles — not only Fire, Earth and Water (§Move).
- **Fire's burning ground as an obstacle (open, design properly):** Fire still needs a way to change movement. Idea (user, 2026-12-10): burning ground can't be entered (capacity 0 in the Ground, as under obstacles), and whoever stands in it must flee at the start of the next turn. Details are hard — a creature surrounded by fire, flyers, who picks the hex to flee to.

## Assign when needed

Concepts without an owner (user, 2026-12-16). None is part of an Element's core identity; each gets an owner only once an Element needs it.
- **Stealing an equipped Item:** the Item moves to one of your creatures. An Item that isn't equipped has no controller, and anyone can equip it, so picking one up isn't theft.
- **Stealing cards:** steal draw (a card from the opponent's Library or hand into yours) and copying a card from the opponent's hand. Light casting the opponent's revealed cards stays Light's (acting on what is revealed).
- **Acting on the opponent's traces:** taking control of a trace, copying the opponent's traces, redirect (a trace acts on other targets).
- **Conversion:** mana of one Element into another. Whoever casts the opponent's cards needs it; it probably goes with stealing cards. The user likes it for Light and Darkness.
- **Control magic:** *"Gain control of target creature."* Taking a creature for good, with no drawback. Chosen not to use for now (user, 2026-12-17).
- **Army of the dead:** raising many dead (zombies, necromancy). Darkness is the likely owner if one is needed: the dead rise in Shadow. Ice's wights come only from chill and are no army.
- **Corruption:** a spreading curse — the creature stays the same object but gains a trait or Element. *"Vampire Bite. Target creature gains Vampire. (At the start of your turn, a Vampire next to a creature without Vampire deals it 1 damage and gains 1 Health.)"* *"Taint. Target creature becomes Darkness in addition to its other Elements."* (needs a rule for what an Element on a permanent does). First thought of for Darkness, which is well equipped without it; not evergreen, maybe a later set mechanic. Notes: a trait needs no new rule; it could be hidden; spreading every turn grows exponentially (like Wildfire), so it spreads by contact or only from the newest member.
- **Blinding and dazzling:** a creature blinded by light. Blinding acts on sight: *"Blind. Until your next turn, target creature can't target anything beyond distance 1."* (stops ranged creatures, melee barely notices). Dazzling acts on Energy, a share of jamming: *"Target creature's abilities cost 1 more Energy until your next turn."* Both would fit Light, which doesn't need them now.
- **Erasing the opponent's Discard:** destroying cards in their Discard, forgetting what happened. Used to be assigned to Water (the river Lethe washes away what happened).
- **Harmful junk:** junk cards that really hurt, by doing something bad while hidden or in the hand. Water's junk is soft junk (§The Mind); harmful junk would be another Element's (Darkness looks natural).
- **Transformation in the Mind and the Aether:** transmute in the Mind (a card becomes another card, or changes Element or type) and a trace becoming a different trace in the Aether. Water owns transformation on the Island (an object replaced by another of the same type from a different card), shared with Fire and Air; transmute used to be marked as probably Water's.
