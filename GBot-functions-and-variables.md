```lua
ENT.teams
```
^This is usually an array of strings ie for my antlion its: ENT.Teams = {"GBOT_EVIL", "GBOT_ALIEN"}.

```lua
ENT.EyeHeight
```
^This is usually a number ie for my antlion its: 24.

```lua
ENT:Tick()
```
^This is a function called by base_gbot automatically that runs every 0.01 seconds while not possessed / controlled.

```lua
ENT:PossessedTick(moveDir, plr)
```
^This is a function called by base_gbot automatically that runs every 0.01 seconds while being possessed / controlled.