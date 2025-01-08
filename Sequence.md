# Sequences
Sequences are the main tool for timing a firework display

They use a cue-based system, where each cue:
* Can be a [Shot](https://github.com/TheClowner/ccFireworks-support/wiki/Shot), [Effect](https://github.com/TheClowner/ccFireworks-support/wiki/Effect), another **Sequence** or a **Command Trigger**
* Has a **delay** from the last cue, in ticks
* Has an **angle** control (for Shots/Effects)
* Fires at one or more Mortars (Shots/Effects)

The Sequence GUI can display 9 cues at a time, but there is no limit on the number of pages you can add

As sequences can trigger other sequences, larger shows may benefit from being split into smaller sub-sequences for easier editing. 

Command Triggers allow you to fire any minecraft/plugin command - great for syncing other elements like sound with your displays!
> The commands are fired from console, so any command that requires a player may not work

![Sequence Editor GUI Example](https://clownercraft.net/static/images/ccFireworks/GUI/SequenceEditor-Overview.png)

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