```lua
ENT.Teams
```
‎‎ <img src="https://github.com/user-attachments/assets/5db07a22-e1ab-4e94-8e9a-6557d4842f23" width="16" i="serverclientvar.png">
^This is usually an array of strings i.e. for my antlion its: ENT.Teams = {"GBOT_EVIL", "GBOT_ALIEN"}.
***
```lua
ENT.EyeHeight
```
‎‎ <img src="https://github.com/user-attachments/assets/5db07a22-e1ab-4e94-8e9a-6557d4842f23" width="16" i="serverclientvar.png">
^This is usually a number i.e. for my antlion its: 24.
***
```lua
ENT:Tick()
```
‎‎ <img src="https://github.com/user-attachments/assets/3f7aa554-d533-4d47-ad82-1bf9acf25f1b" width="16" i="serverfunc.png">
^This is a function called by base_gbot automatically that runs every 0.01 seconds while not possessed / controlled.
***
```lua
ENT:PossessedTick(moveDir, plr)
```
‎‎ <img src="https://github.com/user-attachments/assets/3f7aa554-d533-4d47-ad82-1bf9acf25f1b" width="16" i="serverfunc.png">
^This is a function called by base_gbot automatically that runs every 0.01 seconds while being possessed / controlled.
***
```lua
ENT:Step(targetPos, args)
```
‎‎ <img src="https://github.com/user-attachments/assets/3f7aa554-d533-4d47-ad82-1bf9acf25f1b" width="16" i="serverfunc.png">
^Recommended to run this every frame. This requires a lot more explaining, targetPos is usually a worldspace vector i.e. the player's / enemy's position, args however is a dectionary and its possible arguments are:
 - Speed - A number which defaults to 400,
 - Acceleration - A number which defaults to 800,
 - GoalTolerance - A number which defaults to 32,
 - PathType - A string which defaults to "Chase" but can also be "Follow",
 - LookAhead - A number which defaults to 4
 - Debug - Enables debug rendering, requires "developer 1"
***
```lua
target, ENT:GetBestTarget(args)
```
‎‎ <img src="https://github.com/user-attachments/assets/8d149d8b-131e-4c00-87d3-22618db78ea6" width="16" i="serverclientfunc.png">
^This also requires a lot more explaining, args is a dictionary and its possible arguments are:
 - TargetClass - An array which defaults to {"player"},
 - TargetTeams - An array which defaults to {}, this checks the same strings as ENT.Teams,
 - noLOS - A boolean which defaults to nil, this is Line Of Sight detection usually keep it nil or false,
 - noPOV - A boolean which defaults to nil, this is Point Of View (no targeting enemys behind the npc), usually keep it nil or false,
 - Health - A boolean which defaults to nil, this just makes it bias enemies with lower health,
 - ScoreMod(ent) - A function that returns score, targetable, defaults to nil, look at the template script to see how I used this
***
```lua
ENT:Activity(ACT)
```
‎‎ <img src="https://github.com/user-attachments/assets/3f7aa554-d533-4d47-ad82-1bf9acf25f1b" width="16" i="serverfunc.png">
^This will set the current activity (animation) to ACT which is usually [ACT ENUM](https://wiki.facepunch.com/gmod/Enums/ACT) but can be any number.
***
```lua
ENT:Sequence(seq, spd[optional])
```
‎‎ <img src="https://github.com/user-attachments/assets/3f7aa554-d533-4d47-ad82-1bf9acf25f1b" width="16" i="serverfunc.png">
^This will set the current sequence (animation) to the input i.e. "walk" or "run" as string, usually defined by model so activity is recommended, spd is a number, not required though.
***
```lua
ENT:DealDamage(target, dmg, type)
```
‎‎ <img src="https://github.com/user-attachments/assets/8d149d8b-131e-4c00-87d3-22618db78ea6" width="16" i="serverclientfunc.png">
^This will damage entity target with a damage value of dmg and a DMG_TYPE of type, see [DMG ENUM](https://wiki.facepunch.com/gmod/Enums/DMG) for the DMG enum.
***
```lua
GBOT.AddNextbot(ENT, classname, category)
```
‎‎ <img src="https://github.com/user-attachments/assets/8d149d8b-131e-4c00-87d3-22618db78ea6" width="16" i="serverclientfunc.png">
^This will register an entity along with adding it to the spawnmenu, ENT is just ENT the dictionary in entity scripts, classname is the classname or filename of the entity, the category is what category to add to in the spawnmenu leave that argument nil for base GBOT as the category.
***
```lua
path, GBOT.Pathfind(ent, pos, args)
```
‎‎ <img src="https://github.com/user-attachments/assets/3f7aa554-d533-4d47-ad82-1bf9acf25f1b" width="16" i="serverfunc.png">
^This is mainly internal, shares args with the Step function, returns path.
***
```lua
GBOT.DrawPath(path)
```
‎‎ <img src="https://github.com/user-attachments/assets/8d149d8b-131e-4c00-87d3-22618db78ea6" width="16" i="serverclientfunc.png">
^This is mainly internal + debug, takes in the same path input as GBOT.Pathfind outputs.
***
```lua
GBOT.EndControl(ent, plr)
```
‎‎ <img src="https://github.com/user-attachments/assets/3f7aa554-d533-4d47-ad82-1bf9acf25f1b" width="16" i="serverfunc.png">
^This is mainly internal, used to cancel controlling / possessing.