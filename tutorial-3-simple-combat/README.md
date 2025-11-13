# Tutorial 3: Simple Combat

Learn about multi-step workflows and turn-based state management by building a D&D combat system!

## Overview

This tutorial teaches you how to orchestrate complex, multi-step workflows with turn-based state management and decision trees. You'll build a functional D&D 5th Edition combat system that handles equipment, monster selection, initiative, attack/damage resolution, and multiple end conditions.

## What You'll Learn (Skill Building)

- **Multi-step workflows**: Orchestrating complex processes with multiple phases
- **Turn-based state management**: Tracking mutable state across sequential turns
- **Decision trees**: Handling branching logic (hit/miss, victory/defeat/flee)
- **Script orchestration**: Coordinating multiple Python scripts to build features
- **JSON data exchange**: Using structured data for inter-script communication
- **Error recovery**: Gracefully handling missing equipment, empty databases
- **Narrative generation**: Transforming data into engaging user experiences

## What You'll Build (D&D Feature)

A training arena combat system that:
- Equips characters with class-appropriate starting gear
- Manages a bestiary database with monsters (CR-based selection)
- Rolls initiative to determine turn order
- Executes turn-based combat with attack rolls and damage
- Tracks HP persistently for characters, transiently for monsters
- Handles multiple victory conditions (win, lose, flee, surrender)
- Automatically heals characters after combat
- Presents combat in narrative format with transparent dice rolls

## Prerequisites

- Claude Code installed and configured
- Completed Tutorial 1 (dice rolling) and Tutorial 2 (character stats)
- Basic familiarity with D&D 5e combat (helpful but not required)

## Installation

1. Copy the entire tutorial directory to your skills folder:
   ```bash
   cp -r tutorial-3-simple-combat ~/.claude/skills/dnd-simple-combat
   ```

2. The skill will be automatically available (Claude reads SKILL.md from the directory)

3. Database tables will be automatically created on first use at `~/.claude/data/dnd-dm.db`

4. Seed the bestiary on first use:
   ```bash
   cd ~/.claude/skills/dnd-simple-combat
   python3 scripts/bestiary.py seed
   ```

## Usage Examples

### Starting Your First Combat

```
You: I want Thorin to fight a monster in the training arena

Skill: Let me check if Thorin has equipment...
       [Checks equipment, finds none]
       Equipping Thorin with fighter starting gear...
       ✓ Equipped Thorin with fighter starting gear

       Seeding bestiary with initial monsters...
       ✓ Seeded 2 monsters into bestiary

       Starting combat encounter...

       ⚔️  TRAINING ARENA ⚔️

       You enter the training arena and face a Goblin!

       Initiative:
         - Thorin rolled 12 (total: 14)
         - Goblin rolled 16 (total: 18)

       The Goblin goes first!

       Combat State:
         - Thorin: 11/11 HP, AC 18
         - Goblin: 8/8 HP, AC 15

       The Goblin slashes at you with its scimitar!
       🎲 Attack roll: 8 + 4 = 12 vs AC 18
       Miss! The blade glances off your armor.

       Your turn! What do you do? (attack, flee, surrender)

You: I attack

Skill: You swing your longsword at the Goblin!
       🎲 Attack roll: 15 + 4 = 19 vs AC 15
       💥 HIT! Damage: 7 slashing

       The Goblin now has 1/8 HP remaining.

       The Goblin slashes at you again!
       🎲 Attack roll: 14 + 4 = 18 vs AC 18
       💥 HIT! Damage: 4 slashing

       You now have 7/11 HP remaining.

       Your turn! What do you do?

You: attack

Skill: You swing your longsword at the Goblin!
       🎲 Attack roll: 20 + 4 = 24 vs AC 15
       ⚡ CRITICAL HIT! ⚡

       You roll damage twice: (1d8 + 1d8) + 2 = 11 slashing damage!

       The Goblin falls to the ground, defeated!

       🏆 VICTORY! 🏆

       You have been fully healed and are ready for your next challenge.
       Final HP: 11/11
```

### Fighting a Tougher Monster

```
You: Thorin wants to fight again

Skill: ⚔️  TRAINING ARENA ⚔️

       You enter the training arena and face a Skeleton!

       [Combat proceeds...]
```

### Fleeing Combat

```
You: Actually, I want to flee

Skill: You turn and run from the battle!

       You successfully escape the training arena.
       You have been fully healed.

       Final HP: 11/11
```

## Code Walkthrough

### Architecture Overview

This tutorial uses a **script orchestration** architecture:

```
SKILL.md (Claude orchestrates)
    ↓
    ├── bestiary.py    - Monster database (SQLite + JSON)
    ├── equipment.py   - Gear & AC calculation
    ├── combat.py      - Combat mechanics
    ├── character.py   - Character database (from Tutorial 2)
    └── roll_dice.py   - Dice rolling (from Tutorial 1)
```

Each script is **self-contained** with a CLI interface and outputs JSON for easy parsing.

### Database Schema

#### Bestiary Table (NEW)

```sql
CREATE TABLE bestiary (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE,
    cr REAL NOT NULL,
    stat_block TEXT NOT NULL  -- JSON blob
);
```

**Why hybrid?** The `cr` column allows efficient querying for monster selection, while the JSON `stat_block` provides flexibility for different monster types without schema migrations.

**stat_block JSON format:**
```json
{
    "ac": 15,
    "hp_dice": "2d6",
    "hp_avg": 7,
    "abilities": {
        "str": 8, "dex": 14, "con": 10,
        "int": 10, "wis": 8, "cha": 8
    },
    "attack": {
        "name": "Scimitar",
        "bonus": 4,
        "damage_dice": "1d6+2",
        "damage_type": "slashing"
    }
}
```

#### Equipment Table (NEW)

```sql
CREATE TABLE equipment (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    character_name TEXT NOT NULL,
    slot TEXT NOT NULL,              -- 'weapon', 'armor', 'shield'
    item_name TEXT NOT NULL,
    stats TEXT NOT NULL,              -- JSON blob
    FOREIGN KEY (character_name) REFERENCES characters(name) ON DELETE CASCADE
);

CREATE UNIQUE INDEX idx_character_slot ON equipment(character_name, slot);
```

**Why slots?** The slot system (weapon, armor, shield) allows exactly one item per slot, preventing duplicate armor or weapons while keeping the schema simple.

**stats JSON format (example weapon):**
```json
{
    "name": "Longsword",
    "damage": "1d8",
    "ability": "str"
}
```

**stats JSON format (example armor):**
```json
{
    "name": "Chain Mail",
    "ac": 16,
    "dex_bonus": false
}
```

### Key Scripts

#### bestiary.py

**Purpose**: Manage the monster database

**Key functions:**
- `seed_bestiary()` - Populate with initial monsters (Goblin, Skeleton)
- `select_monster(max_cr)` - Choose appropriate monster for character level
- `add_monster()` - Add custom monsters
- `show_monster()` - Display detailed stat block

**CLI examples:**
```bash
# Seed database
bestiary.py seed

# Select monster for level 1 character (CR 0.25)
bestiary.py select 0.25

# Add custom monster
bestiary.py add "Orc" 0.5 '{"ac": 13, "hp_dice": "2d8+6", ...}'
```

#### equipment.py

**Purpose**: Manage equipment and calculate AC

**Key functions:**
- `equip_starting_gear()` - Assign class-appropriate equipment
- `calculate_ac()` - Compute AC from armor, shield, and DEX
- `get_weapon_stats()` - Get weapon damage and attack bonus for combat

**Starting equipment** is defined in `STARTING_EQUIPMENT` dictionary:
```python
STARTING_EQUIPMENT = {
    "fighter": {
        "armor": {"name": "Chain Mail", "ac": 16, "dex_bonus": False},
        "shield": {"name": "Shield", "ac_bonus": 2},
        "weapon": {"name": "Longsword", "damage": "1d8", "ability": "str"}
    },
    # ...
}
```

**AC calculation logic:**
```python
# Unarmored: 10 + DEX
# Light armor: base AC + DEX
# Heavy armor: base AC only
# Shield: +2 bonus (stacks)
```

#### combat.py

**Purpose**: Execute combat mechanics

**Key functions:**
- `start_combat()` - Initialize encounter, roll initiative, output state
- `character_attack()` - Resolve player attack roll and damage
- `monster_attack()` - Resolve monster attack (auto-attacks)
- `end_combat()` - Apply post-combat effects (healing)

**Attack resolution** (5e rules):
```python
def attack_roll(attack_bonus, target_ac):
    roll = d20()
    if roll == 20: return True, True  # Crit
    if roll == 1: return False, False  # Miss
    return (roll + attack_bonus >= target_ac), False
```

**Damage calculation:**
```python
def damage_roll(damage_dice, is_crit):
    damage = roll_dice(damage_dice)
    if is_crit:
        damage += roll_dice(damage_dice)  # Roll twice
    return damage
```

### SKILL.md Workflow Design

The SKILL.md orchestrates a **5-step workflow**:

1. **Seed Bestiary** (first time only)
2. **Check/Equip Character** (ensure combat-ready)
3. **Start Combat** (initialize, roll initiative)
4. **Combat Loop** (turn-based until end condition)
5. **End Combat** (apply outcome, heal)

**Why this structure?** Breaking combat into discrete steps with JSON outputs makes each phase:
- **Testable**: Can test each script independently
- **Debuggable**: Clear failure points
- **Extensible**: Easy to add features without rewriting core logic
- **Transparent**: Claude can parse JSON and narrate meaningfully

## Key Concepts

### 1. Multi-Step Workflows

Combat is a **multi-phase process** that requires careful orchestration:

```
Check Equipment → Select Monster → Roll Initiative → Turn Loop → End Combat
```

Each phase depends on the previous phase's output. The SKILL.md acts as the **workflow conductor**, calling scripts in the right order and passing data between them.

**Key insight**: Complex features are easier to build when broken into **discrete, sequential steps** with clear inputs and outputs.

### 2. Turn-Based State Management

Combat maintains **mutable state** across turns:
- Character HP (persistent in database)
- Monster HP (transient, tracked by Claude)
- Current turn (character or monster)
- Turn number

**State management strategy:**
- **Persistent state** (character HP) → Update database after each turn
- **Transient state** (monster HP, turn order) → Track in JSON between scripts
- **Calculated state** (AC, attack bonus) → Derive from base stats each time

**Why mix persistent and transient?** Character progression matters long-term, but monsters are ephemeral (fresh HP each encounter).

### 3. Decision Trees

Combat has multiple branching paths:

```
Turn Start
  ├─ Character Turn
  │   ├─ Attack → Hit? → Damage → Monster Dead?
  │   ├─ Flee → Success?
  │   └─ Surrender → Defeat
  └─ Monster Turn
      └─ Attack → Hit? → Damage → Character Dead?
```

Each branch leads to different outcomes. The SKILL.md guides Claude through these decision points with **explicit checks** at each node.

**Example from SKILL.md:**
```
After each turn, check if combat should end:
1. Monster HP ≤ 0: Victory
2. Character HP ≤ 0: Defeat
3. Character fled: Escaped
4. Character surrendered: Defeat
```

### 4. JSON as Data Contract

All scripts output **structured JSON** for Claude to parse:

```json
{
  "attacker": "Thorin",
  "target": "Goblin",
  "attack_roll": 18,
  "attack_bonus": 4,
  "hit": true,
  "damage": 7,
  "monster_hp_after": 1
}
```

**Benefits:**
- **Type-safe**: Clear data structure
- **Parseable**: Claude can extract specific fields
- **Extensible**: Add fields without breaking existing parsing
- **Debuggable**: Can inspect JSON output directly

### 5. Script Composition vs Monolithic Design

This tutorial uses **5 small scripts** instead of one large combat script.

**Advantages:**
- **Reusability**: `roll_dice.py` works in any context
- **Testability**: Each script has clear responsibilities
- **Maintainability**: Bugs are localized to specific scripts
- **Extensibility**: Add new scripts without modifying existing ones

**Trade-off:** More orchestration logic in SKILL.md, but Claude handles this well.

### 6. Error Recovery Patterns

The workflow includes **automatic error recovery**:

```
Character has no equipment?
  → Automatically equip starting gear

Bestiary is empty?
  → Suggest running seed command

Character doesn't exist?
  → Suggest listing characters and creating one
```

**Key insight**: Good workflows **anticipate failure modes** and either fix them automatically or provide clear guidance.

## Testing Your Skill

Install the skill and try these test cases:

### Setup Phase
- ✅ Seed bestiary (should add 2 monsters)
- ✅ Create a level 1 fighter with Tutorial 2
- ✅ Verify character has no equipment initially

### Combat Flow
- ✅ Start combat with unequipped character (should auto-equip)
- ✅ Verify initiative rolls correctly
- ✅ Execute full combat with hits and misses
- ✅ Observe character HP decreasing when hit
- ✅ Observe monster HP decreasing when hit
- ✅ Get a critical hit (may need multiple attempts)
- ✅ Win combat (character heals to full)

### Alternative Endings
- ✅ Start combat and flee (character heals)
- ✅ Start combat and surrender (character HP unchanged)
- ✅ Lose combat (character at 0 HP)

### Equipment System
- ✅ Check AC calculation for different armor types
- ✅ Verify weapon stats match class (fighter uses STR, rogue uses DEX)
- ✅ Test all 4 classes (fighter, wizard, rogue, cleric)

### Bestiary Management
- ✅ List monsters
- ✅ Show individual monster
- ✅ Add custom monster
- ✅ Select monster by max CR

### Edge Cases
- ✅ Character with very high AC (monster always misses)
- ✅ Character with low HP (dies in 1-2 hits)
- ✅ Monster with low HP (dies in 1 hit)
- ✅ Natural 1 (automatic miss even with high bonus)
- ✅ Natural 20 (automatic hit even with low bonus)

## Extension Ideas

Want to expand this tutorial? Try adding:

- **Multiple monsters**: 2 goblins vs 1 character
- **Action economy**: Dash, dodge, help, hide actions
- **Advantage/disadvantage**: 5e mechanic for situational bonuses
- **Special abilities**: Implement monster abilities like Goblin's Nimble Escape
- **Spell casting**: Basic spell attacks and saving throws
- **Conditions**: Poisoned, stunned, restrained effects
- **Cover mechanics**: Half/three-quarters cover for ranged attacks
- **Experience points**: Award XP on victory, track toward leveling
- **Loot drops**: Random treasure after victory
- **Combat log**: Export full combat history to file

## Next Steps

Ready to generate content? Move on to:
- **Tutorial 4: NPC Generator** - Use LLM generation for creative content
- **Tutorial 5: Encounter Builder** - Manage multiple monsters with CR budgets

## Troubleshooting

**Bestiary not seeding?**
- Check database permissions on `~/.claude/data/`
- Verify Python has sqlite3 module (built-in)
- Try manually running: `python3 scripts/bestiary.py seed`

**Character not found during combat?**
- Use Tutorial 2 to create a character first
- Verify character name spelling (case-sensitive)
- Run: `python3 scripts/character.py list`

**Equipment not calculating AC correctly?**
- Check armor stats in `equipment.py` STARTING_EQUIPMENT dict
- Verify character DEX modifier calculation
- Remember: Heavy armor doesn't add DEX to AC

**Monster always goes first?**
- Initiative is d20 + DEX modifier for both
- High DEX monsters (Goblin has +2) often win
- This is correct D&D mechanics!

**Weapon damage seems wrong?**
- Verify damage_dice format: "1d8+2" not "d8+2"
- Check ability modifier is being added
- Critical hits roll dice twice, then add modifier once

**Skill not following workflow?**
- Ensure SKILL.md paths point to correct script locations
- Check script execute permissions: `chmod +x scripts/*.py`
- Verify JSON parsing isn't breaking on unexpected formats

## Learn More

- [D&D 5E Combat Rules](https://www.dndbeyond.com/sources/basic-rules/combat)
- [Challenge Rating](https://www.dndbeyond.com/sources/basic-rules/monsters#ChallengeRating)
- [Equipment](https://www.dndbeyond.com/sources/basic-rules/equipment)
- [SQLite JSON Functions](https://www.sqlite.org/json1.html)
- [Python subprocess module](https://docs.python.org/3/library/subprocess.html)
