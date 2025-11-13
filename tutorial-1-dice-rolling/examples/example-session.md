# Example Dice Rolling Session

Simple examples showing the dice roller in action.

## Basic Rolls

```
User: d20
Skill: Rolling 1d20...
       [15] = 15

User: 2d6
Skill: Rolling 2d6...
       [4, 5] = 9

User: d8
Skill: Rolling 1d8...
       [6] = 6
```

## Rolls With Modifiers

```
User: d20+5
Skill: Rolling 1d20+5...
       [12] +5 = 17

User: 2d6+3
Skill: Rolling 2d6+3...
       [3, 4] +3 = 10

User: d8-1
Skill: Rolling 1d8-1...
       [2] -1 = 1
```

## Advantage and Disadvantage

```
User: d20 advantage
Skill: Rolling d20 with advantage...
       [15] [8] (advantage) = 15

User: d20 disadvantage
Skill: Rolling d20 with disadvantage...
       [15] [8] (disadvantage) = 8
```

## Drop Lowest (Character Creation)

```
User: 4d6 drop lowest
Skill: Rolling 4d6, dropping lowest...
       [4, 3, 6, 2] → Dropped [2]
       [4, 3, 6] = 13
```

## Common D&D Scenarios

```
# Attack roll
User: d20+5
Skill: Rolling 1d20+5...
       [14] +5 = 19

# Damage roll
User: 2d6+3
Skill: Rolling 2d6+3...
       [5, 4] +3 = 12

# Saving throw
User: d20+2
Skill: Rolling 1d20+2...
       [11] +2 = 13

# Fireball damage
User: 8d6
Skill: Rolling 8d6...
       [4, 3, 6, 2, 5, 1, 4, 6] = 31
```
