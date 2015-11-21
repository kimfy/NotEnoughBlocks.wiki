# Welcome to the NotEnoughBlocks documentation

### What?
NotEnoughBlocks is a [Minecraft](minecraft.net) mod that creates blocks out of textures from a resource pack.

### Why?
It was made because nothing like it is out there and I felt like filling in that empty space and because I was annoyed by having to switch resource packs all the goddamn time.

### How?
By putting a resource pack inside `minecraft/config/notenoughblocks/resourcepacks` NEB will scan this folder, find whatever ends with .zip, extract and move it to `minecraft/resources/notenoughblocks/textures/blocks`. When it's done moving it'll suffix the resource pack with `.disabled` so the process is not done every time the game starts. Moving on it will go through a hard-coded block list and check if the texture for that block exists by checking for it's texture in the `resources` folder. Example

```
Scanning through block list...
Block: Wooden Door
Textures: wooden_door_upper, wooden_door_lower
Checks if both files exists
Next block...
```

For every block that exists, it adds it to a new list to then be printed out in JSON format like this. Example:

```
  {
    "displayName": "Wooden Door",
    "shape": "door",
    "textures": [
      "Conquest32_door_wood_upper",
      "Conquest32_door_wood_lower",
      "Conquest32_door_wood_lower",
      "Conquest32_door_wood_lower",
      "Conquest32_door_wood_lower",
      "Conquest32_door_wood_lower"
    ],
    "hardness": 3.0,
    "resistance": 10.0,
    "stepSound": "wood",
    "material": "rock",
    "creativeTab": "buildingblocks",
    "opaque": true,
    "stained": false,
    "harvestLevel": 0,
    "beaconBase": false,
    "silkTouch": true,
    "enchantAmplifier": false,
    "maxStackSize": 64,
    "slipperiness": 0.68,
    "lightLevel": 0.0,
    "lightOpacity": 255,
    "canBlockGrass": false,
    "blockParticleGravity": 1.0,
    "mobility": 0,
    "enableStats": false,
    "useNeighborBrightness": false
  }
```

All you have to do is supply the resource pack and NotEnoughBlocks does the rest!

[Get started!](#)