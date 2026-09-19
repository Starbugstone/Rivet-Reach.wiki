# Lava

Lava forms lakes deep underground in newly explored terrain, just above bedrock. Explore carefully: touching it burns you, and dropped items that touch it are destroyed.

## Finding lava

Naturally generated deep cave pools reach **Y = −240**, sixteen blocks above the bedrock base at Y = −256. Their floors follow the cave shape. Bring blocks to build a safe ledge and an empty [Bucket](Item-bucket) before approaching.

![A naturally generated near-bedrock lava lake](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/lava-natural-lake.png?v=720f90da34dd)

Previously generated chunks keep their original terrain. Explore ungenerated chunks for current world content; existing chunks are never rebuilt to add lakes or rooms. Lava buckets also work in older terrain.

## Collecting and placing

Craft an iron [Bucket](Item-bucket) at a workbench. Hold it and right-click a lava **source** within reach to obtain a [Lava bucket](Item-lava-bucket). Flowing lava cannot be scooped up.

Right-click a block face with the filled bucket to place a lava source. The empty bucket returns to the same slot, so these actions also work with a full inventory. Lava held in a bucket does not burn you or other inventory items.

![The orange-filled lava bucket held in the game](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/lava-bucket-held.png?v=18f770d961b0)

## Slow flow, finite sources

Lava advances once per second and spreads up to **three blocks** horizontally on level ground. It prefers downward routes and recedes when its supplying source is removed. Water advances four times as often and reaches seven blocks.

**Lava cannot renew sources.** Putting two sources beside an empty space never creates another source. The renewable 2×2 water-pool arrangement does not work with lava.

![Placed lava spreading across a stone deck](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/lava-flow.png?v=708cdce812a0)

## Making Lava Rock

When **flowing water** reaches a **lava source** from above or beside it, the source turns into [Lava Rock](Item-lava-rock). The resulting dark volcanic-glass block is stable and requires a **diamond pickaxe** to harvest. Water sources alone do not trigger this reaction, and flowing lava does not become Lava Rock.

![Flowing water converts the contacted source into Lava Rock](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/alpha-playtest/lava-rock-reaction.png?v=aa03af9dc754)

This reaction capture is from the September 19, 2026 Alpha review player, using a controlled surface basin.

## Burning and lost items

- Touching lava immediately costs **two hearts**, then another two hearts every half second. Ordinary armor does not reduce this damage.
- After leaving lava, you remain on fire for **four seconds**, losing half a heart each second. Step into water to extinguish the fire.
- Any dropped stack touching lava is destroyed completely, including items dropped on death. Collect valuables from a safe ledge.
- Creative mode prevents damage and extinguishes fire. Respawn also clears burning.

![Flames mark a burning player while hearts fall](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/lava-burning.png?v=49b432d511cf)

Saving preserves remaining fire time, health, placed lava and filled buckets. Pausing or closing the game grants no extra burn time.

A compatible [multiblock tank](Tanks) can store lava through its bucket controls, ten litres at a time. Different liquids cannot share its contents. Water pumps, boilers and small water buffers retain their existing water requirements.

These captures are from the September 13, 2026 lava review player. The stone deck is a verification setup; the underground lake is generated terrain.

[All items](Items) · [Pumps and water](Pumps-and-water) · [Home](Home)

For automatic source collection, craft a [Ranged Liquid Pump](Ranged-Liquid-Pump) from a Pump and Floater Rock, then pipe the lava to a tank.
