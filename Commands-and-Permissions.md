The main command for ccFireworks is `/ccfirework` or one of it's aliases: `/ccfrw /ccfireworks /frw /fw`

At present, there is only one permission - `ccFireworks.command.use` for all commands.    
All commands, unless otherwise noted, should work from console and command blocks.    

### Shot
`/ccfrw shot create <name> <type>` - create a new shot    
`/ccfrw shot clone <oldShot> <newName>` - create a new shot as a copy of an existing shot    
`/ccfrw shot delete <name>` - delete a shot    
`/ccfrw shot edit <name>` - open the shot editor GUI    

`/ccfrw shot fire <name> atLocation [world] <x> <y> <z> <Direction - N|S|E|W> [angle]` - fire the shot at a specific location    
`/ccfrw shot fire <name> atMe <Direction N|S|E|W> [angle]` - fire a shot at your location *Player only*    
`/ccfrw shot fire <name> atMortar <mortarName> [angle]` - Fire a shot at a mortar    

In the above commands, direction is which axis to base rotation on - i.e. N is North, S south, etc.     
Angle is the offset of the shot, in degrees. 0.0 is vertical, negative values supported.    
Multiple mortars can be specified with commas seperating `name1,name2,name3` etc.     

### Effect
`/ccfrw effect create <name>` - create a new effect    
`/ccfrw effect clone <oldEffect> <newName>` - create a new effect as a copy of an existing effect    
`/ccfrw effect delete <name>` - delete an effect    
`/ccfrw effect edit <name>` - open the effect editor GUI    

`/ccfrw effect fire <name> atLocation [world] <x> <y> <z> <Direction - N|S|E|W>` - fire the effect at a specific location    
`/ccfrw effect fire <name> atMe <Direction N|S|E|W>` - fire an effect at your location *Player only*    
`/ccfrw effect fire <name> atMortar <mortarName>` - Fire an effect at a mortar    
In the above commands, direction is which axis to base rotation on - i.e. N is North, S south, etc.     
Multiple mortars can be specified with commas seperating `name1,name2,name3` etc.     

### Mortar
`/ccfrw mortar create <name>` - create a mortar    
`/ccfrw mortar delete <name>` - delete a mortar    
`/ccfrw mortar setLoc <name> [world] <x> <y> <z> <direction NSEW>` - set the location of a mortar, including which direction to apply angles in.     

### Sequence
`/ccfrw sequence create <name>` - Create a sequence   
`/ccfrw sequence delete <name>` - Delete a sequence   
`/ccfrw sequence edit <name>` - Open the Sequence editor GUI   
`/ccfrw sequence clone <name> <newName>` - Create a clone of a sequence   
`/ccfrw sequence fire <name>` - Trigger a sequence to fire it's cues   