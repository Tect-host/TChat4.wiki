| Comparator | Definition            |
|------------|------------------------|
| <          | Less than              |
| >          | Greater than           |
| <=         | Less or equal than     |
| >=         | Greater or equal than  |
| ==         | Equals                 |
| !=         | Not equals             |
| \|\|       | OR                     |
| \&\&       | AND                    |
| =~         | Match                  |

# [IF]
Indicates a comparison between two values

Example:
```yaml
- "[IF] %player_world% != world_nether" # Everything inside this IF will only be executed if the player is NOT in the world_nether world
- "[MESSAGE] &aYou are not in world_nether!"
```

# [ELSE IF]
If the primary comparison ([IF]) is not fulfilled, this condition will be checked

Example:
```yaml
- "[ELSE IF] %player_world% == world_nether" # Everything inside this IF will only be executed if the player is IN the world_nether world
- "[MESSAGE] &aYou are in world_nether!"
```

# [ELSE]
If none of the conditions are met ([IF and [ELSE IF] if present), the actions inside the [ELSE] will be executed

Example:
```yaml
- "[ELSE]"
- "[MESSAGE] Else actions"
```

# [FI]
(FI is IF in reverse) Indicates that the condition ends here and thereafter, the actions belong to another conditional or to none.
It is not necessary to use this action in commands where there is only one conditional, but it is necessary if there is more than one IF.

Example:
```yaml
- "[FI]"
- "[MESSAGE] Actions without conditional"
```

# Full example

```yaml
- "[IF] %player_is_op% == true"
- "[MESSAGE] &aYou are OP!"
- "[ELSE IF] %player_has_permission_tchat.admin% != false"
- "[MESSAGE] &2You have permissions!"
- "[ELSE]"
- "[MESSAGE] &cYou don't have permissions to use this command!"
- "[FI]"
- "[IF] %player_ping% <= 100"
- "[MESSAGE] Your ping is &agood"
- "[ELSE]"
- "[MESSAGE] &cYour ping is &cbad"
```