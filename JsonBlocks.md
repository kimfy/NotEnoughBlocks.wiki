# JsonBlocks

JsonBlocks is a module to NotEnoughBlocks that will let you create your own blocks through `.json` files. This is extremely easy but some blocks and shapes requires you to specify textures in a specific order.

### Important Information
The following information is extremely important, I highly suggest you read through it if you plan on creating your own blocks. 

The way reading `.json` files and categorizing blocks works is it reads them in alphabetical order and only processes one `.json` file at a time. This means that if you decide to add new blocks to your files after you have created it and launched the game you might notice every id in the game has been shifted by how many blocks you created. This happens because of my use of metadata values in the game. Be very careful with this. If you want to add more files later on, make sure your `.json` file is named in a way that it won't conflict with older files. Example:

Let's say I created a file by the start of my playthrough called `Conquest-remix.json` where I wrote a bunch of blocks in all kinds of shapes. If I decided to create a new file, I couldn't name it `Blocks.json` because B comes before C in the alphabet. If I ignored this and went on with it, Forge would warn me before I went into the game that `hey, these blocks don't exist no more! Do you want to proceed?`. If I _still_ decided to go on, all ID's would have been shifted and I'd loose all the blocks. So be smart about how you lay them out, it's not rocket science, as long as you know the alphabet you should be good.

### General Information
Blocks are categorized by their unique properties, like `material`, `stepSound` and most importantly `shape`. The amount of sub blocks you can have in one block is decided by what `shape` your block is as some blocks store their rotation for example as a metadata value or data value. More about that [here](http://minecraft.gamepedia.com/Data_values).

## Getting started
There are some "templates" you can use when creating a block. These are applied when specifying the `shape` of your block. If all you want is a Stone block, the only `json` you need to write is:

```
{
    "blocks": [
        {
            "displayName": "Stone",
            "texture": "stone"
        }
    ]
}
```

That is the simplest block you can create, it will have these properties assigned by default:

| Property              | Value          |
|-----------------------|----------------|
| displayName           | Stone          |
| shape                 | normal         |
| texture               | stone          |
| hardness              | 1.5            |
| resistance            | 10.0           |
| stepSound             | stone          |
| material              | rock           |
| creativeTab           | buildingblocks |
| opaque                | true           |
| stained               | false          |
| harvestLevel          | 0              |
| beaconBase            | false          |
| silkTouch             | true           |
| enchantAmplifier      | false          |
| maxStackSize          | 64             |
| slipperiness          | 0.68           |
| lightLevel            | 0.0            |
| lightOpacity          | 255            |
| canBlockGrass         | false          |
| blockParticleGravity  | 1.0            |
| mobility              | 0              |
| enableStats           | true           |
| useNeighborBrightness | false          |