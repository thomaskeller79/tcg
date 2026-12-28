# Terminology review — worklist

Worklist for `PLAN.md` Track A item 39: every basic term and property, checked one by one. Abilities and keywords are left for their own design pass. **(issue)** marks a problem already on record (details in item 39). A resolved row names its decision; the current terms live in `../glossary.md`.

| Label | Terms | Status | Notes |
|---|---|---|---|
| S1 | Power, Health, damage | **resolved** | D168 |
| S2 | Energy, drain, recharge | **resolved** | D169 |
| P1 | Name | **resolved** | kept unchanged (2026-11-07) |
| P2 | Subtypes → **traits**; ability subtypes → **actions** | **resolved** | D170; action names still open (Track C item 10) |
| P3 | Cost and its pips: colored, hybrid, generic (rainbow pip) | open | D166 |
| P4 | Speed: Slow, Quick, Reactive, Instant | open | |
| P5 | Cast condition | open | |
| P6 | ID, timestamp | open | |
| P7 | `source` | open | |
| P8 | Section, position | open | **(issue)** "position" also names the terrain a permanent stands on |
| P9 | Location (terrain + Slice; an equipped Item's carrier) | open | |
| P10 | Parent, controller, payer | open | **(issue)** "payer" rejected as weak, no replacement |
| P11 | Elements | open | |
| P12 | Copy limit | open | |
| P13 | Duration | open | |
| P14 | Physical / non-physical trace | open | |
| P15 | Behavior, neutral turn | open | |
| P16 | Mana pool | open | |
| P17 | Mana production | open | |
| P18 | Capacity | open | |
| P19 | Drawn-this-cycle flag (green/red leyline) | open | |
| P20 | Bonded terrains, bond | open | |
| P21 | Carried Items | open | **(issue)** no word for the carrier (bearer, holder, carrier floated) |
| P22 | Occupants | open | |
| O1 | Card | open | **(issue)** collection card vs. card object in the Mind |
| O2 | Permanent, Actor, Object | open | D170: a permanent is Champion, Companion, Creature, Structure, Item or Remnant — Terrain is not; an umbrella word for both is open |
| O3 | Umbrella for Creature, Companion, Champion | open | **(issue)** "Unit" proposed |
| O4 | Types: Creature, Companion, Champion, Structure, Item, Remnant, Terrain, Spell | **resolved** | D170: type on cards and Island objects only; traces have none |
| O5 | Trace, card trace, ability trace, Physical Trace | open | **(issue)** naming a trace by its source breaks for copies; D170: traces are reached by action or through `source`. D181: **ability trace** = every trace an ability left (all but the Refresh and Setup traces), the word cards use to act on traces; kinds of trace go by action and activated/triggered |
| O6 | Remnant | open | **(issue)** working name |
| O7 | Castable permanent | open | |
| Z1 | Mind, Aether, Island | open | **(issue)** does "Matter" stay |
| Z2 | Hand, Library, Discard; Past, Pending, Future | open | |
| Z3 | Map, board, hex, cell, terrain, Terrain Type | open | |
| Z4 | Slice: Root, Ground, Sky; Structure slot | open | |
| Z5 | Home ground, neutral ground, home tile, landmark, void, realm | open | |
| R1 | Mana, pool, Element | open | |
| R2 | Bond, bonded, connection, leyline, network | open | |
| R3 | Knotting, on hold / paused, credit | open | |
| R4 | Collapse Network | open | |
| R5 | Terrain deck | open | |
| A1 | Cast vs. activate | open | **(issue)** "activate" everywhere proposed |
| A2 | Summon, create, put, copy | open | |
| A3 | Fell / falls, destroy, cease to exist | open | |
| A4 | Raise, Bounce, Flicker, Remand, Un-summon | open | |
| A5 | Draw, discard, mill | open | being merged into move (Track A item 56) |
| A6 | Look at, reveal, investigate | open | **(issue)** one instruction or two |
| A7 | Gains vs. has | open | **(issue)** |
| T1 | Match, round, turn, phase, phase names | open | |
| T2 | Neutral A, Neutral B | open | |
| T3 | Priority, priority window | open | |
| C1 | Controller, owner, Neutral, dormant | open | |
| C2 | View, belief, observer, observation, certain / deduced | open | |
| C3 | Belief object, Pretend, Mimic, face, ghost, decoy, collapse, contradiction | open | |
| C4 | Creation triple | open | **(issue)** working name |
| K1 | Shadow (the concealment keyword, Track A item 99) | open | **(issue)** working name (2026-12-02); it can't be Darkness, an Element (D175); also considered Gloom, Shroud, Veil, Nightfall |
| K2 | Current turn (the part of the Aether conditions about the past read, D180) | settled | Replaced by the section **Recent** (D184, 2026-12-28): conditions read Recent and Pending; card text still says "this turn". Names for groups of sections (Afterglow, Spotlight, Dawn): `PLAN.md` item 39 |
