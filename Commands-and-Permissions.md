The main command for ccFireworks is `/ccfirework` or one of it's aliases: `/ccfrw /ccfireworks /frw /fw`

To use ccFireworks, you need the **`ccFireworks.use`** permission.
All commands, unless otherwise noted, should work from console and command blocks.    

Folders
> All Shot, Effect, Mortar and Sequence names support folders, use `/` in the name to denote a folder - i.e. `myFolder/myShot`   
> These folders are displayed in the Selector GUIs when editing Effects/Sequences, so are a good way to keep your shots organised

### General Commands
`/frw reload` - Reload all Shots/Effects/Mortars/Sequences from file
`/frw help` - View help ingame

### Shot
`/frw shot create <name> <type>` - create a new shot    
`/frw shot clone <oldShot> <newName>` - create a new shot as a copy of an existing shot    
`/frw shot delete <name>` - delete a shot    
`/frw shot edit <name>` - open the shot editor GUI    

`/frw shot fire <name> atLocation [world] <x> <y> <z> <Direction - N|S|E|W> [angle]` - fire the shot at a specific location    
`/frw shot fire <name> atMe <Direction N|S|E|W> [angle]` - fire a shot at your location *Player only*    
`/frw shot fire <name> atMortar <mortarName> [angle]` - Fire a shot at a mortar    

In the above commands, direction is which axis to base rotation on - i.e. N is North, S south, etc.     
Angle is the offset of the shot, in degrees. 0.0 is vertical, negative values supported.    
Multiple mortars can be specified with commas seperating `name1,name2,name3` etc.     

### Effect
`/frw effect create <name>` - create a new effect    
`/frw effect clone <oldEffect> <newName>` - create a new effect as a copy of an existing effect    
`/frw effect delete <name>` - delete an effect    
`/frw effect edit <name>` - open the effect editor GUI    

`/frw effect fire <name> atLocation [world] <x> <y> <z> <Direction - N|S|E|W>` - fire the effect at a specific location    
`/frw effect fire <name> atMe <Direction N|S|E|W>` - fire an effect at your location *Player only*    
`/frw effect fire <name> atMortar <mortarName>` - Fire an effect at a mortar    
In the above commands, direction is which axis to base rotation on - i.e. N is North, S south, etc.     
Multiple mortars can be specified with commas seperating `name1,name2,name3` etc.     

## Mortar Commands
`/frw mortar create <MortarPath>`
> Create a new mortar, at your current location.    Direction will be based on where you are facing

`/frw mortar delete <MortarPath>`
> Delete an existing mortar

`/frw mortar setLoc <MortarPath> [World] [X] [Y] [Z] [Direction] [Angle]`
> Set in-game location, either uses your location or the given co-ords.

`/frw mortar setDirection <MortarPath> <N|S|E|W>`
> Set the Mortar's cardinal direction

`/frw mortar setAngle <MortarPath> <Angle>`
> Set the Mortar's firing angle offset

Set the Mortar's firing angle offset

## Sequence Commands

`/frw sequence create <SequencePath>`
> Create a new Sequence

`/frw sequence clone <SequencePath> <NewPath>`
> Create a copy of an existing Sequence

`/frw sequence edit <SequencePath>`
> Open the Sequence Editor GUI

`/frw sequence delete <SequencePath>`
> Delete an existing Sequence

`/frw sequence fire <SequencePath>`
> Trigger a sequence to fire