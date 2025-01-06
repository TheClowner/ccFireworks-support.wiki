The main command for ccFireworks is `/ccfirework` or one of it's aliases: `/ccfrw /ccfireworks /frw /fw`

To use ccFireworks, you need the `ccFireworks.use` permission.
All commands, unless otherwise noted, should work from console and command blocks.    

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

### Mortar
`/frw mortar create <name>` - create a mortar    
`/frw mortar delete <name>` - delete a mortar    
`/frw mortar setLoc <name> [world] <x> <y> <z> <direction NSEW>` - set the location of a mortar, including which direction to apply angles in.     

### Sequence
`/frw sequence create <name>` - Create a sequence   
`/frw sequence delete <name>` - Delete a sequence   
`/frw sequence edit <name>` - Open the Sequence editor GUI   
`/frw sequence clone <name> <newName>` - Create a clone of a sequence   
`/frw sequence fire <name>` - Trigger a sequence to fire it's cues   