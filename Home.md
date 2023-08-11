# Effects
Here is a comprehensive list of effects the system supports. This will be updated and more effects are added.

| Effect         | Value  | Descriptors                                             | Notes                                                                                                                                                                                         |
|----------------|--------|---------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**Roll Modification** |
| ASSET          | Number | [roll type] [stat] [skill]                              | Adds an asset to the roll. Capped at 2                                                                                                                                                        |
| MAXASSET       | Number | [roll type] [stat] [skill]                              | Modifies the maximum assets allowed                                                                                                                                                           |
| EFFORT         | Number | [roll type] [stat] [skill]                              | Applies a free level of effort to a roll. Limited by the character's maximum effort                                                                                                           |
| MAXEFF         | Number | [roll type] [stat]                                      | Adjusts the maximum effort that can be applied                                                                                                                                                |
| EASE           | Number | [roll type] [stat] [skill]                              | Eases the difficulty of a roll by a given number of steps                                                                                                                                     |
| HINDER         | Number | [roll type] [stat] [skill]                              | Hinders the difficulty of a roll by a given number of 
| STAT           | Number | [stat]                                                  | Adds a flat number to stat rolls                                                                                                                                                              |
| SKILL          | Number | [stat] [skill]                                          | Adds a flat number to skill rolls*                                                                                                                                                            |
| ATK            | Number | [stat]                                                  | Adds a flat number to attack rolls*                                                                                                                                                           |
| DEF            | Number | [stat]                                                  | Adds a flat number to defense rolls*                                                                                                                                                          |
| INIT           | Number | [stat]                                                  | Adds a flat amount to initiative rolls                                                                                                                                                        |
| HEAL           | Number | [stat]                                                  | Adds a flat amount to healing 
|**Health and Healing** |actions                                                                                                                                                         |
| RECOVERY       | Number | -                                                       | Adds a flat amount to recovery rolls                                                                                                                                                          |
| INGOREIMPAIRED | -      | -                                                       | Causes the character to ignore the penalties of being impaired                                                                                                                                |
| SHIELD         | Number | [stat] [damage type]                                    | Damage to a character is dealt to the SHIELD effect first. If a stat or damage type is specified, then only damage matching the given stat or type is applied to the SHIELD effect.           |
| REGEN          | Number | [stat]                                                  | Regain a number of stat points at the start of every turn. Does not work if dead                                                                                                              |
|**Damage Modification** |
| DMG            | Number | [stat] [damage type]                                    | Adds a flat amount to damage rolls                                                                                                                                                            |
| DMGO           | Number | [stat] [damage type]                                    | Take damage at the start of the character's turn.                                                                                                                                             |
| PIERCE         | Number | [damage type]                                           | Causes damage dealt to bypass an amount of Armor. If no damage type is specified then this will pierce only untyped armor. If a damage type is specified, it will pierce only that armor type |
|**Cost Modification** |
| EDGE           | Number | [roll type] [stat]                                      | Adjusts a character's Edge                                                                                                                                                                    |
| COST           | Number | [stat] armor                                            | Modifies the amount of a stat pool paid to activate abilities or apply effort                                                                                                                 |
|**Armor Modification** |
| ARMOR          | Number | [damage type] "all"                                     | Increases armor. If no extra tags are given, then this will only increase armor against untyped, 'generic' damage.                                                                            |
| SUPERARMOR     | Number | [stat] [damage type]                                    | A character's super armor is immune to all damage piercing effect. DOES NOT ADD ARMOR                                                                                                         |
| IMMUNE         | Number | [damage type] "all"                                     | Takes 0 damage of the specified type. If no damage type is specified then this grants immunity to untyped 'generic' damage.                                                                   |
| VULN           | Number | [damage type] "all"                                     | Take increased damage of the specified type. If no damage type is specified then this grants immunity to untyped 'generic' damage.                                                            |
steps                                                                                                                                   |
|**Training Modification** |
| TRAIN          | -      | [roll type] [stat] [attack range] [weapon type] [skill] | Train in a specific type of roll (stacks with other training).                                                                                                                                |
| SPEC           | -      | [roll type] [stat] [attack range] [weapon type] [skill] | Specialize in a specific type of roll.                                                                                                                                                        |
| INABILITY      | -      | [roll type] [stat] [attack range] [weapon type] [skill] | Gain inability in a specific type of roll.                                                                                                                                                    |
|**Advantage / Disadvantage** |
| ADV            | -      | [roll type] [stat] [skill]                              | Causes d20 rolls to instead roll 2d20 and keep the highest                                                                                                                                    |
| DISADV         | -      | [roll type] [stat] [skill]                              | Causes d20 rolls to instead roll 2d20 and keep the lowest                                                                                                                                     |
| GRANTADV       | -      | [roll type] [stat] [skill]                              | Causes d20 rolls that target the creature with this effect to instead roll 2d20 and keep the highest                                                                                          |
| GRANTDISADV    | -      | [roll type] [stat] [skill]                              | Causes d20 rolls that target the creature with this effect to instead roll 2d20 and keep the lowest                                                                                           |
|**NPC Modification** |
| LEVEL          | Number | [roll type] [stat]                                      | Modifies the level of an NPC, which affects their difficulty                                                                                                                                  |

* [roll type] = stat, skill, attack/atk, defense/def, init, heal
* [stat] = might, speed, intellect
* [skill] = any skill name
* [damage type] = any damage type. if no damage type is specified, then the damage type is treated as untyped 'generic' damage.
* [attack range] = immediate, short, long, very long
* [weapon type] = light, medium, heavy
* \* If a roll has a modifier greater than 3, it will be converted to the appropriate difficulty reduction.

### Conversion Effects

These effects allow a character to swap one stat out for another. "Original stat" refers to the stat the stat that would be used if there were no conversion effect. "New stat" refers to the stat that the player can choose to use instead of the original stat.

If you specify "any" or "all" for the original stat, the player will be prompted when any stat is used for the given action
If you specify "any" or "all" for the new stat, then the character will be allowed to choose any stat to replace the original stat with for the given action

| Effect                                        | Notes                                                                                                                                                                                                       |
|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CONVERT(defense, [new stat]): [original stat] | When a character would make a defense roll matching the [original stat], the defense prompt will allow the player to select the [new stat] instead.                                                         |
| CONVERT(cost, [new stat]): [original stat]    | When a character would spend stats for effort or to activate an ability, if the stat spent matches the [original stat], the player will be prompted to choose either the [original stat] or the [new stat]. |