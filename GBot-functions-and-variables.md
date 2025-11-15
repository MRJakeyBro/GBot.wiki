```lua
ENT.Teams
```
^This is usually an array of strings i.e. for my antlion its: ENT.Teams = {"GBOT_EVIL", "GBOT_ALIEN"}.
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
ENT.EyeHeight
```
^This is usually a number i.e. for my antlion its: 24.
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
ENT:Tick()
```
^This is a function called by base_gbot automatically that runs every 0.01 seconds while not possessed / controlled.
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
ENT:PossessedTick(moveDir, plr)
```
^This is a function called by base_gbot automatically that runs every 0.01 seconds while being possessed / controlled.
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
ENT:Step(targetPos, args)
```
^This requires a lot more explaining, targetPos is usually a worldspace vector i.e. the player's / enemy's position, args however is a dectionary and its possible arguments are:
 - Speed - A number which defaults to 400,
 - Acceleration - A number which defaults to 800,
 - GoalTolerance - A number which defaults to 32,
 - PathType - A string which defaults to "Chase" but can also be "Follow",
 - LookAhead - A number which defaults to 4
its recommended to run this every frame.
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
ENT:GetBestTarget(args)
```
^This also requires a lot more explaining, args is a dictionary and its possible arguments are:
 - TargetClass - An array which defaults to {"player"},
 - TargetTeams - An array which defaults to {}, this checks the same strings as ENT.Teams,
 - LOS - A boolean which defaults to nil, this is Line Of Sight detection usually keep it true,
 - Health - A boolean which defaults to nil, this just makes it bias enemies with lower health,
 - ScoreMod(ent) - A function that returns score, targetable, defaults to nil, look at the template script to see how I used this
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
ENT:Activity(ACT)
```
^This will set the current activity (animation) to ACT which is usually https://wiki.facepunch.com/gmod/Enums/ACT but can be any number.
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
ENT:Sequence(seq, spd[optional])
```
^This will set the current sequence (animation) to the input i.e. "walk" or "run" as string, usually defined by model so activity is recommended, spd is a number, not required though.
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
ENT:DealDamage(target, dmg, type)
```
^This will damage entity target with a damage value of dmg and a DMG_TYPE of type, see https://wiki.facepunch.com/gmod/Enums/DMG for the DMG enum.
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
GBOT.AddNextbot(ENT, classname, category)
```
^This will register an entity along with adding it to the spawnmenu, ENT is just ENT the dictionary in entity scripts, classname is the classname or filename of the entity, the category is what category to add to in the spawnmenu leave that argument nil for base GBOT as the category.
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
path, GBOT.Pathfind(ent, pos, args)
```
^This is mainly internal, shares args with the Step function, returns path.
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
GBOT.DrawPath(path)
```
^This is mainly internal + debug, takes in the same path input as GBOT.Pathfind outputs
---------------------------------------------------------------------------------------------------------------------------------------------------------
```lua
GBOT.EndControl(ent, plr)
```
^This is mainly internal, used to cancel controlling / possessing.