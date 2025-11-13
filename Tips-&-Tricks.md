
## Field Layout
* In the real world, larger fireworks are set further back from the crowd, with smaller effects closer. This is primarily for safety as the larger effects are more dangerous, but following this can add extra realism. 
* You'll often find you need more positions in the front for smaller fireworks, and fewer for the larger ones. 
* Having an odd number of positions allows you to keep an single centre point.
* For realism, you can include a safety zone and fallout area, in the real world these will be at least 25m (more likely at least 50m for professional displays) around the firework area.   
  The safety zone can often take the form of natural features, like a lake or river. 
* Make sure your spectators are within 64 blocks of all the mortars, as this is how far firework explosions can render. _Unless you adjust the `entity-tracking-range` setting on both the server and client. _

![Launch Field Layout Example](https://clownercraft.net/static/images/ccFireworks/ccFireworks-firingLayoutExample.png)
> An example field layout, similar to the one used for ccFireworks' demo displays

## Effect Design
* Randomness is your friend! Fireworks in the real world rarely fire at exactly the same angle, height or speed, keeping some randomness will help your display feel more real.

## Display Sequence
* Not everything has to be in the air! Many shows, particularly **pyromusicals**, have a large number of lower effects, such as comets, fountains or mines. 
* Make sure to create dynamics in your display, you need quiet and busy moments throughout.
  Displays often have several 'fake' finale's throughout - wherer you build up to what seems like the end, before dropping back and doing it again. This can make your display very engaging, and is particularly common when timed to music. 
* Be selective with effects, height and colours
  * If you stick to a colour palette for a section, this both makes the display more cohesive, but means you can have a powerful moment when you break from the status quo. The same can apply with the types of effect, height and angles. 
* Be wary of going too big. Sadly Minecraft's particle limit can be quite restrictive, so you may find things look much more impressive with less fireworks/simpler effects overall. 

## Minecraft Limitations
* In Java Edition, the default view distance of firework explosions is 64 blocks.     
  > You can increase this with the `entity-broadcast-range-percentage` in your server.properties **and** the 'Entity Distance' setting in your client video settings. You need to adjust both in order to see from further distances. 
* The vanilla firework trail (i.e. the white particles) can be seen within 32 blocks.
* Minecraft has a particle limit of 16,384 particles. Exceeding this will cause your fireworks to disappear faster than expected/not display correctly. The table below shows the approximate particle counts for each vanilla firework shape:
  | Firework Shape | Plain | With Trail |
  |----------------|-------|------------|
  | Small Ball     | 98    | ~1300      |
  | Large Ball     | 387   | 4000+      |
  | Star.          | 122   | ~1600      |
  | Creeper.       | 266   | ~3500      |
  | Burst          | 72    | ~930       |
