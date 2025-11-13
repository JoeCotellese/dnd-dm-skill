# Example Combat Interaction

This example shows a complete combat encounter from start to finish.

## Setup

Character: **Thorin** (Level 1 Fighter)
- STR: 15 (+2), DEX: 14 (+2), CON: 13 (+1)
- HP: 11/11
- No equipment yet

## Interaction

```
User: I want Thorin to fight a monster in the training arena

Claude: Let me check if Thorin has equipment...

[Runs: equipment.py show Thorin]

No equipment found for Thorin. I'll equip him with fighter starting gear.

[Runs: equipment.py equip Thorin fighter]

✓ Equipped Thorin with fighter starting gear
  - Armor: Chain Mail (AC 16)
  - Shield: +2 AC
  - Weapon: Longsword (1d8+STR)

Now let's seed the bestiary if needed...

[Runs: bestiary.py seed]

✓ Seeded 2 monsters into bestiary

Starting combat encounter...

[Runs: combat.py start Thorin 0.25]

⚔️  TRAINING ARENA ⚔️

You enter the training arena and face a **Goblin**!

**Initiative:**
  - Thorin rolled 12 + 2 (DEX) = **14**
  - Goblin rolled 16 + 2 (DEX) = **18**

The Goblin goes first!

**Combat State:**
  - **Thorin**: 11/11 HP, AC 18
  - **Goblin**: 8/8 HP, AC 15

---

**Goblin's Turn:**

[Runs: combat.py monster-attack Goblin 4 1d6+2 Thorin 18]

The Goblin slashes at you with its scimitar!
  🎲 Attack roll: 8 + 4 = **12** vs AC 18
  **Miss!** The blade glances off your armor.

**Your turn!** What do you do? (attack, flee, surrender)

---

User: I attack

Claude: You swing your longsword at the Goblin!

[Runs: combat.py character-attack Thorin Goblin 15 8]

  🎲 Attack roll: 15 + 4 = **19** vs AC 15
  💥 **HIT!**

  Damage: 1d8 + 2 = **7 slashing**

The Goblin staggers back, badly wounded!
  - **Goblin**: 1/8 HP remaining

---

**Goblin's Turn:**

[Runs: combat.py monster-attack Goblin 4 1d6+2 Thorin 18]

The Goblin desperately slashes at you again!
  🎲 Attack roll: 14 + 4 = **18** vs AC 18
  💥 **HIT!** (Just barely!)

  Damage: 1d6 + 2 = **4 slashing**

You feel the sting of the blade!
  - **Thorin**: 7/11 HP remaining

**Your turn!** What do you do?

---

User: attack

Claude: You swing your longsword with renewed determination!

[Runs: combat.py character-attack Thorin Goblin 15 1]

  🎲 Attack roll: **20** + 4 = 24 vs AC 15
  ⚡ **CRITICAL HIT!** ⚡

You roll damage twice!
  Damage: (1d8 + 1d8) + 2 = **11 slashing**

Your blade cleaves through the Goblin with devastating force!
The Goblin falls to the ground, defeated.

---

🏆 **VICTORY!** 🏆

[Runs: combat.py end Thorin victory]

You have triumphed in the training arena!
✓ Thorin has been fully healed.

**Final Status:**
  - **Thorin**: 11/11 HP (fully healed)
  - **Goblin**: Defeated

You stand victorious, ready for your next challenge!
```

## Key Teaching Points

This example demonstrates:

1. **Equipment check** - Automatically equips character if needed
2. **Bestiary seeding** - One-time setup
3. **Initiative rolls** - D20 + DEX modifier, monster won
4. **Turn order** - Goblin goes first, then alternates
5. **Attack resolution** - D20 + bonus vs AC
6. **Damage calculation** - Weapon dice + modifier
7. **Critical hit** - Natural 20, roll damage twice
8. **Victory** - Monster HP ≤ 0, character heals
9. **State tracking** - HP tracked through entire combat
10. **Narrative style** - Clear, engaging, shows dice rolls
