# Crates and warehouses

Use Bulk Crates to keep one common material in a large physical store. A [Crate Controller](Item-crate-controller) lets you use connected crates as one warehouse without making a wireless inventory.

## Make a Bulk Crate

At a **Workbench**, surround one Chest with eight Planks to make one [Bulk Crate](Item-bulk-crate).

![Bulk Crate recipe in the item browser](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/crates/crate-recipe.png?v=f5da9046aef6)

![Crate ingredients arranged in the Workbench](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/crates/crate-crafting.png?v=80ed06cefff4)

A crate holds up to **16,384** of one ordinary item. The first item you put in assigns its type. The front label shows the stored item and count.

![A Bulk Crate showing its stored item on the front](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/crates/crate-front-stock.png?v=2da50f5d9ab5)

Open a crate with **Use/right-click** or **Interact**. Move stacks normally. To reserve an empty crate, hold an item on the cursor or select it in your hotbar, then choose **LOCK TO ITEM**. Unlocking an empty crate makes it available for another material.

![A crate interface with its assigned item locked](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/crates/crate-locked-interface.png?v=fbf63caf3b34)

Filled batteries and tanks cannot enter crates because their contents are individual. Store them in a Chest instead. Empty a crate before mining it; the game keeps its stored items safe rather than spilling a warehouse onto the ground.

![Crafted crate in the Workbench interface](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/crates/crate-crafted.png?v=312afaf00406)

## Build a warehouse

At a **Machinist's Bench**, combine one Bulk Crate, one Machine Casing, two Gold Ingots, two Iron Ingots, two Item Pipes and one Iron Cog to make a Crate Controller.

![Crate Controller recipe in the item browser](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/crates/controller-recipe.png?v=e784c4dd6d27)

![Controller ingredients in the Machinist’s Bench](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/crates/controller-crafting.png?v=d330afca96cb)

Place one controller beside your crates. Face-connected crates form one warehouse, up to **64 crates**. The controller has no separate capacity: it shows the physical crates in pages of sixteen, and removing it leaves every crate untouched. A connected bank can contain only one controller.

![Crate Controller showing connected physical crates](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/crates/controller-interface.png?v=eb80c46022dd)

Every participating crate must be resident. If terrain is unavailable, the controller waits instead of using it as an invisible connection. An oversized bank or a second controller is not a valid shared warehouse; open its individual crates or correct the layout.

![A connected crate warehouse](https://raw.githubusercontent.com/wiki/Starbugstone/Rivet-Reach/images/crates/crate-warehouse.png?v=59b487380cd2)

## Use Item Pipes

Connect [Item Pipe](Item-item-pipe) to a crate or controller as usual. Configure the pipe end with a held [Wrench](Item-wrench): red Output sends items out; blue Input receives them. Receivers start at priority 50 for machines/furnaces, 40 for controllers, 30 for direct crates and 20 for Chests. Higher eligible priorities receive first; equal priorities rotate fairly. A controller fills matching assigned crates before unlocked empty crates. Use the [item-pipe routing guide](Item-pipe-routing) to change a receiver's saved priority.

A direct pipe and a controller do not double a crate's output. Full or mismatched crates simply leave the item at its source. See [Pipes](Pipes) for connection controls.

Save with Escape before quitting. Save/Load preserves each crate's item, count and lock; controller membership rebuilds from the placed crates.

Screenshots: native Windows development player, 19 September 2026. This constructed Survival review platform uses scripted fixture resources. Capacity and warehouse limits are working balance defaults.

[All items](Items) · [Pipes](Pipes) · [Machine interfaces](Machine-interfaces) · [Home](Home)

[Seeing your factory from a distance](Factory-visibility) shows current model visibility and an elevated tank view.
