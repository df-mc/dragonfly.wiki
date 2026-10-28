# v0.11.6

Released 28th October 2026.

This version includes protocol support for 1.26.60, adds the connection states 1.26.60 gives to fire and redstone wire, and brings spectator mode in line with vanilla

## Changes

### **block**
- Added connection states to fire through `FireConnections`, which now burns on the flammable blocks beside and above it when it is not standing on the ground
- Added connection states to redstone wire through `WireConnections`, drawn to the side or up the blocks around it and recalculated as those blocks change, including wire one block up or down diagonally
- Doors can now be placed by clicking a replaceable block such as tall grass, taking its place

### **chunk**
- Block states missing properties are now filled in with the block's default properties when decoded, and their chunks marked as legacy so derived states are recalculated: the game added properties in 1.26.60 without bumping the block state version
- Added `MarkLegacyStates()` to `Chunk`
- Improved light calculation, biome decoding and paletted storage performance

### **player**
- Spectators no longer take fall damage, drop their inventory on death, trigger block collisions, interact with entities they stand on, receive item cooldowns or obstruct block placement
- Switching to spectator mode now closes open containers, wakes the player from a bed, stops gliding and stops using items
- Added the "Sleeping through this night" message sent to sleeping players once everyone required is asleep

### **server**
- Spectator mode set as the default game mode is now sent to joining players
- Documented how clients find the NetherNet endpoint and which ports must be exposed in `NetherNetConfig`

### **session**
- Spectators are now sent a spectator ability layer, keeping them flying and passing through blocks without being able to build, mine or interact
- Off-hand entity interactions and item releases now resend inventories rather than failing
- Ignored the `ServerboundStonecutterSetRecipe`, `ServerboundCursorItemDrag`, `ServerboundMatchmakingCancel` and `ServerboundRegisterAudioContent` packets rather than reporting them as unhandled
- Added `CloseContainer()` to `Session`

### **world**
- Added `DefaultProperties()` to `BasicBlockRegistry`, returning the properties of a block's default state
- Added `SetOpts.KeepRedstonePower` for block changes that do not affect the power a block receives or emits
- Spectators are no longer counted when checking whether enough players are sleeping to skip the night
- Scheduled ticks now follow a block to its derived state when a chunk is upgraded, so they still run

## Breaking Changes

### **block**
- `Fire` and `RedstoneWire` now carry a `Connections` field
- `RedstoneWireStepDowner.CanRedstoneWireStepDown()` now takes a `world.BlockSource` instead of a `*world.Tx`

### **chunk**
- `BlockRegistry` now requires a `DefaultProperties()` method

### **player/skin**
- Removed the `PlayFabID` field from `Skin`: the PlayFab ID is now sent from the player's identity data

### **world**
- `RedstoneFullPowerConductor()` now takes a `world.BlockSource` instead of a `*world.Tx`

## Bug Fixes

### **block**
- Fixed stairs forming a corner when continued by stairs on the wrong side, or not forming one when continued by stairs of a different block type
- Fixed door hinges being chosen only from the blocks beside the lower half of the door
- Fixed straw bed sleepers being lost when the world is saved

### **mcdb**
- Fixed chunks saved before their derived states were recalculated being treated as upgraded when next loaded
