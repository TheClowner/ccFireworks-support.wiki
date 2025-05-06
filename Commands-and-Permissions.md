The main command for ccFireworks is `/frw` or one of it's aliases: `/ccfrw /ccfireworks /ccfirework /fw`

To use ccFireworks, you need the **`ccFireworks.use`** permission.

All commands, unless otherwise noted, should work from console and command blocks.    
Command arguments should tab-complete.

> **Folders**    
> All Shot, Effect, Mortar and Sequence names support folders, use `/` in the name to denote a folder - e.g. `myFolder/myShot`.
> These folders are displayed in the Selector GUIs when editing Effects/Sequences, so are a good way to keep your shots organised.   
> 
> Folder contents don't always appear when tab-completing.    
> If you've just typed a `/` press the right arrow key to see the tab-complete options. 

Arguments in **`<>` are required**, _`[]` are optional_

### General Commands
`/frw reload`
> Reload all Shots/Effects/Mortars/Sequences from file

`/frw help`
> View help ingame

`/frw rocketEditor`
> Edit vanilla firework effects (Creates a new firework, or mimics the rocket you hold)

### Shot
`/frw shot create <name> <type>`
> Create a new shot, valid types are `ROCKET`, `PROJECTILE` or `PARTICLE`

`/frw shot clone <name> <newName>`
> Create a copy of an existing shot

`/frw shot delete <name>` 
> Delete a shot    

`/frw shot edit <name>` 
> Open the shot editor GUI    

`/frw shot fire <name> atMe [Direction N|S|E|W] [angle]` 
> Fire a shot at your location *Player only*    

`/frw shot fire <name> atLocation [world] <x> <y> <z> <Direction N|S|E|W> <angle>` 
> Fire a shot at a specific location    

`/frw shot fire <name> atMortar <mortarName> [angle]` 
> Fire a shot at a Mortar    

> `Direction` is a cardinal direction the audience is facing.    
> `Angle` is the angle the shot is fired at, 0 being vertical.   
> Multiple mortars can be selected with comma seperation, e.g. `mortar1,mortar2,mortar3`

### Effect
`/frw effect create <name>` 
> Create a new effect    

`/frw effect clone <oldEffect> <newName>` 
> Create a copy of an existing effect    

`/frw effect delete <name>` 
> delete an effect    

`/frw effect edit <name>` 
> open the effect editor GUI    

`/frw effect fire <name> atMe [Direction N|S|E|W]` 
> Fire an effect at your location *Player only*    

`/frw effect fire <name> atLocation [world] <x> <y> <z> <Direction N|S|E|W>` 
> Fire an effect at a specific location    

`/frw effect fire <name> atMortar <mortarName>` 
> Fire an effect at a Mortar    

> `Direction` is a cardinal direction the audience is facing.    
> Multiple mortars can be selected with comma seperation, e.g. `mortar1,mortar2,mortar3`

## Mortar Commands
`/frw mortar create <name>`
> Create a new mortar, at your current location.    
> Direction will be based on where you are facing

`/frw mortar delete <name>`
> Delete an existing mortar

`/frw mortar setLoc <name> [World] [X] [Y] [Z] [Direction] [Angle]`
> Set in-game location, either uses your location or the given co-ords.

`/frw mortar setDirection <name> <N|S|E|W>`
> Set the Mortar's cardinal direction

`/frw mortar setAngle <name> <Angle>`
> Set the Mortar's firing angle offset

## Sequence Commands

`/frw sequence create <name>`
> Create a new Sequence

`/frw sequence clone <name> <newName>`
> Create a copy of an existing Sequence

`/frw sequence edit <name>`
> Open the Sequence Editor GUI

`/frw sequence delete <name>`
> Delete an existing Sequence

`/frw sequence fire <name>`
> Trigger a sequence to fire