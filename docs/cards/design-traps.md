# Design traps

*Card designs the rules allow but that need care. Check a new card against this list before it goes into a set.*

---

## Changing what other effects read (D182)

Lasting effects apply trace by trace from left to right in the Aether, over each object's base values (D182). An effect that changes what other effects read — copy, control, types and traits, the effects MTG applies in its lowest layers — only reaches effects to its right. Design these carefully, and test each against lords and other lasting effects already in play.

- **Copy is one-time.** A copy takes the original's base values: what a Bounce would keep (name, type, traits, abilities, numbers, cost, Speed), without lasting effects. A temporary copy is a card design: copy once, and grant an ability that changes the creature back, storing the old values the way the Silencing Tower's "Silenced X" stores X. Changes made while it was a copy are lost when it changes back.
- **Control may change through a lasting effect;** overlapping steals go by order, the rightmost wins. A lord left of the steal still sees the old controller: a stolen creature keeps its old controller's "allied creatures get +1 Power" and doesn't get yours. A card whose steal should feel complete may be better as a one-time change.
- **Types and traits** granted to the right of an effect that reads them come too late: Sky Banner ("Allies with Flying get +1 Power") left of Wind Shrine ("Allies have Flying") gives a flyer no bonus (`PLAN.md` Track A item 125, the test case).
- **Lasting sets** ("creatures have Power 1") wipe everything to their left, and hide one-time changes beneath them until they end: a one-time "+2 Power" under the set shows nothing. Keep them rare; prefer ± or the trigger patterns in item 125.
