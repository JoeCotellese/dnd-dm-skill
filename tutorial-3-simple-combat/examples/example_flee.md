# Example: Fleeing Combat

This example shows a character fleeing from combat.

## Setup

Character: **Elara** (Level 1 Wizard)
- STR: 8 (-1), DEX: 14 (+2), CON: 12 (+1)
- HP: 7/7
- Equipment: Quarterstaff (1d6+STR), no armor (AC 12)

## Interaction

```
User: Elara wants to fight a skeleton

Claude: Starting combat encounter...

[Runs: combat.py start Elara 0.25]

⚔️  TRAINING ARENA ⚔️

You enter the training arena and face a **Skeleton**!

**Initiative:**
  - Elara rolled 18 + 2 (DEX) = **20**
  - Skeleton rolled 8 + 2 (DEX) = **10**

You go first!

**Combat State:**
  - **Elara**: 7/7 HP, AC 12
  - **Skeleton**: 11/11 HP, AC 13

**Your turn!** What do you do? (attack, flee, surrender)

---

User: I attack with my quarterstaff

Claude: You swing your quarterstaff at the Skeleton!

[Runs: combat.py character-attack Elara Skeleton 13 11]

  🎲 Attack roll: 9 + 1 = **10** vs AC 13
  **Miss!** Your staff passes through the creature's ribcage.

---

**Skeleton's Turn:**

[Runs: combat.py monster-attack Skeleton 4 1d6+2 Elara 12]

The Skeleton slashes at you with its shortsword!
  🎲 Attack roll: 17 + 4 = **21** vs AC 12
  💥 **HIT!**

  Damage: 1d6 + 2 = **6 piercing**

The blade cuts deep!
  - **Elara**: 1/7 HP remaining

**Your turn!** What do you do?

---

User: This is too dangerous! I flee!

Claude: You turn and run from the Skeleton!

[Runs: combat.py end Elara fled]

You successfully escape the training arena!

✓ Elara has been fully healed.

**Final Status:**
  - **Elara**: 7/7 HP (fully healed)
  - **Skeleton**: Still standing (11/11 HP)

You live to fight another day. Perhaps some preparation would help next time?
```

## Key Teaching Points

This example demonstrates:

1. **Flee option** - Available on any player turn
2. **Strategic retreat** - Smart when low HP
3. **Healing on flee** - Character heals just like victory
4. **Monster persistence** - Monster HP doesn't matter when fleeing
5. **No penalties** - Fleeing is a valid tactical choice

## Design Note

In Tutorial 3, fleeing always succeeds (simple implementation). Future tutorials could add:
- DEX saving throw to escape
- Opportunity attack from monster
- Partial XP for damage dealt
- Character must be above 0 HP to flee
