# Character Creation Examples

Examples showing the complete character creation workflow with rolled stats.

## Example 1: Fighter with Rolled Stats (Accept First Try)

```
User: Create a fighter named Thorin with rolled stats

Skill: Rolling ability scores (4d6 drop lowest, 6 times)...

       Rolling 4d6, dropping lowest...
       [4, 4, 3, 1] → Dropped [1]
       [4, 4, 3] = 11

       Rolling 4d6, dropping lowest...
       [4, 6, 6, 5] → Dropped [4]
       [6, 6, 5] = 17

       Rolling 4d6, dropping lowest...
       [2, 1, 1, 5] → Dropped [1]
       [2, 1, 5] = 8

       Rolling 4d6, dropping lowest...
       [2, 3, 5, 5] → Dropped [2]
       [3, 5, 5] = 13

       Rolling 4d6, dropping lowest...
       [3, 6, 2, 1] → Dropped [1]
       [3, 6, 2] = 11

       Rolling 4d6, dropping lowest...
       [1, 1, 4, 6] → Dropped [1]
       [1, 4, 6] = 11

       Rolled: [17, 13, 11, 11, 11, 8]

       Auto-assigned for Fighter:

       | Ability | Score | Modifier |
       |---------|-------|----------|
       | STR     |   17  |    +3    |
       | CON     |   13  |    +1    |
       | DEX     |   11  |    +0    |
       | WIS     |   11  |    +0    |
       | CHA     |   11  |    +0    |
       | INT     |   8   |    -1    |

       Accept? (y/n)

User: y

Skill: ✓ Created Thorin (fighter, Level 1)

       Thorin (fighter, Level 1)
       ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
       STR: 17 (+3)
       CON: 13 (+1)
       DEX: 11 (+0)
       INT:  8 (-1)
       WIS: 11 (+0)
       CHA: 11 (+0)

       HP: 11/11
       Proficiency: +2
```

## Example 2: Wizard with Adjustments

```
User: Create wizard Elara with rolled stats

Skill: Rolling ability scores...
       Rolled: [16, 14, 13, 12, 10, 9]

       Auto-assigned for Wizard:

       | Ability | Score | Modifier |
       |---------|-------|----------|
       | INT     |   16  |    +3    |
       | DEX     |   14  |    +2    |
       | CON     |   13  |    +1    |
       | WIS     |   12  |    +1    |
       | CHA     |   10  |    +0    |
       | STR     |   9   |    -1    |

       Accept? (y/n)

User: n

Skill: What would you like to change?

User: put the 14 in CON instead

Skill: Updated:

       | Ability | Score | Modifier |
       |---------|-------|----------|
       | INT     |   16  |    +3    |
       | DEX     |   13  |    +1    |
       | CON     |   14  |    +2    |
       | WIS     |   12  |    +1    |
       | CHA     |   10  |    +0    |
       | STR     |   9   |    -1    |

       Accept? (y/n)

User: y

Skill: ✓ Created Elara (wizard, Level 1)

       Elara (wizard, Level 1)
       ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
       STR:  9 (-1)
       DEX: 13 (+1)
       CON: 14 (+2)
       INT: 16 (+3)
       WIS: 12 (+1)
       CHA: 10 (+0)

       HP: 8/8
       Proficiency: +2
```

## Example 3: Multiple Adjustments

```
User: Create rogue Shadowstep with rolled stats

Skill: Rolled: [15, 14, 13, 12, 11, 8]

       Auto-assigned for Rogue:

       | Ability | Score | Modifier |
       |---------|-------|----------|
       | DEX     |   15  |    +2    |
       | STR     |   14  |    +2    |
       | CON     |   13  |    +1    |
       | INT     |   12  |    +1    |
       | WIS     |   11  |    +0    |
       | CHA     |   8   |    -1    |

       Accept? (y/n)

User: n

Skill: What would you like to change?

User: swap STR and CHA

Skill: Updated:

       | Ability | Score | Modifier |
       |---------|-------|----------|
       | DEX     |   15  |    +2    |
       | STR     |   8   |    -1    |
       | CON     |   13  |    +1    |
       | INT     |   12  |    +1    |
       | WIS     |   11  |    +0    |
       | CHA     |   14  |    +2    |

       Accept? (y/n)

User: n

Skill: What would you like to change?

User: give WIS the 13

Skill: Updated:

       | Ability | Score | Modifier |
       |---------|-------|----------|
       | DEX     |   15  |    +2    |
       | STR     |   8   |    -1    |
       | CON     |   11  |    +0    |
       | INT     |   12  |    +1    |
       | WIS     |   13  |    +1    |
       | CHA     |   14  |    +2    |

       Accept? (y/n)

User: y

Skill: ✓ Created Shadowstep (rogue, Level 1)
```

## Example 4: Manual Stat Assignment

```
User: Create paladin Marcus with STR 16, DEX 10, CON 14, INT 8, WIS 12, CHA 15

Skill: ✓ Created Marcus (paladin, Level 1)

       Marcus (paladin, Level 1)
       ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
       STR: 16 (+3)
       DEX: 10 (+0)
       CON: 14 (+2)
       INT:  8 (-1)
       WIS: 12 (+1)
       CHA: 15 (+2)

       HP: 12/12
       Proficiency: +2
```

## Example 5: Viewing and Listing Characters

```
User: Show Thorin

Skill: Thorin (fighter, Level 1)
       ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
       STR: 17 (+3)
       CON: 13 (+1)
       DEX: 11 (+0)
       INT:  8 (-1)
       WIS: 11 (+0)
       CHA: 11 (+0)

       HP: 11/11
       Proficiency: +2

User: List all characters

Skill: Characters:
         • Elara (wizard, Level 1)
         • Marcus (paladin, Level 1)
         • Shadowstep (rogue, Level 1)
         • Thorin (fighter, Level 1)
```

## Example 6: Updating Stats

```
User: Thorin leveled up to level 2

Skill: ✓ Updated Thorin

       Thorin (fighter, Level 2)
       ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
       STR: 17 (+3)
       CON: 13 (+1)
       DEX: 11 (+0)
       INT:  8 (-1)
       WIS: 11 (+0)
       CHA: 11 (+0)

       HP: 11/18
       Proficiency: +2

User: Increase Thorin's STR to 18

Skill: ✓ Updated Thorin

       Thorin (fighter, Level 2)
       ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
       STR: 18 (+4)
       CON: 13 (+1)
       DEX: 11 (+0)
       INT:  8 (-1)
       WIS: 11 (+0)
       CHA: 11 (+0)

       HP: 11/18
       Proficiency: +2

User: Thorin took 8 damage

Skill: ✓ Updated Thorin

       Thorin (fighter, Level 2)
       ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
       STR: 18 (+4)
       CON: 13 (+1)
       DEX: 11 (+0)
       INT:  8 (-1)
       WIS: 11 (+0)
       CHA: 11 (+0)

       HP: 3/18
       Proficiency: +2
```

## Example 7: Error Handling

```
User: Show Gandalf

Skill: Error: Character 'Gandalf' not found

       Would you like to:
       - List all characters with "list"
       - Create Gandalf with "create wizard Gandalf with rolled stats"

User: Create fighter Thorin with rolled stats

Skill: Error: Character 'Thorin' already exists

       Did you mean to:
       - Show Thorin's stats with "show Thorin"
       - Update Thorin with "update Thorin"
       - Delete and recreate (warning: this will erase the character)
```
