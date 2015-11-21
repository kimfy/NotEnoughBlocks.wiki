# JsonBlocks

JsonBlocks is a module to NotEnoughBlocks that will let you create your own blocks through `.json` files. This is extremely easy but some blocks and shapes requires you to specify textures in a specific order.

>__Note__. `JSON` files go in `.../minecraft/config/notenoughblocks/json/`

### Important Information
The following information is extremely important, I highly suggest you read through it if you plan on creating your own blocks. 

The way reading `.json` files and categorizing blocks works is it reads them in alphabetical order and only processes one `.json` file at a time. This means that if you decide to add new blocks to your files after you have created it and launched the game you might notice every id in the game has been shifted by how many blocks you created. This happens because of my use of metadata values in the game. Be very careful with this. If you want to add more files later on, make sure your `.json` file is named in a way that it won't conflict with older files. Example:

Let's say I created a file by the start of my playthrough called `Conquest-remix.json` where I wrote a bunch of blocks in all kinds of shapes. If I decided to create a new file, I couldn't name it `Blocks.json` because B comes before C in the alphabet. If I ignored this and went on with it, Forge would warn me before I went into the game that `hey, these blocks don't exist no more! Do you want to proceed?`. If I _still_ decided to go on, all ID's would have been shifted and I'd loose all the blocks. So be smart about how you lay them out, it's not rocket science, as long as you know the alphabet you should be good.

### General Information
Blocks are categorized by their unique properties, like `material`, `stepSound` and most importantly `shape`. The amount of sub blocks you can have in one block is decided by what `shape` your block is as some blocks store their rotation for example as a metadata value or data value. More about that [here](http://minecraft.gamepedia.com/Data_values).

## Getting started
There are some "templates" you can use when creating a block. These are applied when specifying the `shape` of your block. If all you want is a Stone block, the only `json` you need to write is:

```json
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

### All properties
Click on the property name for more information.

| Property              | Type    | Description                                                                                    | Default Value       |
|-----------------------|---------|------------------------------------------------------------------------------------------------|---------------------|
| displayName           | String  | Name of this block                                                                             | "Name of the Block" |
| unlocalizedName       | String  |                                                                                                | null                |
| identifier            | String  |                                                                                                | null                |
| shape                 | String  | The shape of this block                                                                        | "normal"            |
| texture               | String  | The name of the texture to use. Must be located in resources folder                            | null                |
| textures              | Array   | An array containing textures for the block. Used for multi textured blocks.                    | null                |
| drop                  | String  | Sets the drop of this block. Drops itself if null.                                             | null                |
| drops                 | Array   | Used for when you want multiple items to drop when breaking this block.                        | null                |
| lore                  | String  | A string of text to display on this item's tooltip.                                            | null                |
| multiLore             | Array   | An array containing lines of lore to put on this tooltip.                                      | null                |
| oreDict               | String  | String containing what Ore Dictionary group to put this block in.                              | null                |
| oreDicts              | Array   | Array containing multiple Ore Dictionary groups.                                               | null                |
| hardness              | float   | Defines how many hits it takes to break this block.                                            | 1.5                 |
| resistance            | float   | Defines how resistant this block is to explosions.                                             | 10.0                |
| stepSound             | String  | Sets the type of sound to play when breaking or placing this block. Also walked on.            | stone               |
| material              | String  | The material of this block.                                                                    | rock                |
| creativeTab           | String  | What creative tab to put this item in.                                                         | buildingblocks      |
| opaque                | boolean | If this block is not opaque(full 1*1 cube) set to false. Advanced users only.                  | true                |
| stained               | boolean | If this block is stained, set to true. Advanced users only as stained_glass is a category.     | false               |
| toolType              | String  | A string containing what tool can harvest this block. E.g shovel, pickaxe, axe...              | null                |
| harvestLevel          | int     | What metal group can harvest this block.                                                       | 0                   |
| beaconBase            | boolean | If this block should be counted as a valid beacon base block.                                  | false               |
| silkTouch             | boolean | If true, this block can be silk touched.                                                       | true                |
| enchantAmplifier      | boolean | If set to true, this block can be used to boost the enchant level in an enchantment table.     | false               |
| maxStackSize          | int     | Sets the amount of this block you can hold in one slot. (Ender Pearl = 16)                     | 64                  |
| slipperiness          | float   | Sets the slipperiness floating point value of this block, the higher it is, the more slippery. | 0.68                |
| sensitivity           | String  | Used when creating pressure plates.                                                            | null                |
| deadBush              | boolean | Used for coloring a dead bush. Advanced users only.                                            | null                |
| lightLevel            | float   | The amount of light this block emits. (Glowstone = 1)                                          | 0.0                 |
| lightOpacity          | int     | How much light this block blocks from going through.                                           | 255                 |
| canBlockGrass         | boolean | If this block is a grass block, set to true. Advanced users only.                              | false               |
| blockParticleGravity  | float   |                                                                                                | 1.0                 |
| mobility              | int     |                                                                                                | 0                   |
| enableStats           | boolean |                                                                                                | true                |
| useNeighborBrightness | boolean |                                                                                                | false               |

These are all the allowed values you can set on your block. Note that the ones that have both a String and Array, for example the `texture` and `textures` property cannot both be set, use only one of them.

### Shapes (`shape`)
Shapes have been implemented as a way of specifying what type of block you want to create. They've also been implemented because most shapes need a seperate render.

| Shape                   | Comment                                                                     | Texture Information                                                       |
|-------------------------|-----------------------------------------------------------------------------|---------------------------------------------------------------------------|
| normal                  | The default shape. 1x1 cube like a stone or cobblestone.                    |                                                                           |
| stair                   |                                                                             |                                                                           |
| slab                    |                                                                             |                                                                           |
| glass                   |                                                                             |                                                                           |
| stained_glass           |                                                                             |                                                                           |
| wall                    |                                                                             |                                                                           |
| fence                   |                                                                             |                                                                           |
| anvil                   |                                                                             |                                                                           |
| brewing_stand           |                                                                             |                                                                           |
| pressure_plate          |                                                                             |                                                                           |
| beacon                  |                                                                             |                                                                           |
| bed                     |                                                                             |                                                                           |
| bush                    |                                                                             |                                                                           |
| button                  |                                                                             |                                                                           |
| cactus                  |                                                                             |                                                                           |
| cake                    |                                                                             |                                                                           |
| carpet                  |                                                                             |                                                                           |
| cauldron                |                                                                             |                                                                           |
| cocoa                   |                                                                             |                                                                           |
| crop                    | Wheat, carrot, potato                                                       |                                                                           |
| daylight_detector       |                                                                             |                                                                           |
| deadbush                |                                                                             |                                                                           |
| directional             | Furnace like block where the 1st index of  `textures` will face the player. | The texture at index 2 will be the face                                   |
| door                    |                                                                             | Texture at 0th index is the top of the door, 1st index is the lower part. |
| double_plant            |                                                                             |                                                                           |
| dragon_egg              |                                                                             |                                                                           |
| enchanting_table        |                                                                             |                                                                           |
| falling                 |                                                                             |                                                                           |
| fence_gate              |                                                                             |                                                                           |
| farmland                |                                                                             |                                                                           |
| flower                  |                                                                             |                                                                           |
| flower_pot              |                                                                             |                                                                           |
| grass                   |                                                                             | Index - 0: bottom, 1: top, 2: side, 3: side overlay, 4: side snowed.      |
| ice                     |                                                                             |                                                                           |
| ladder                  |                                                                             |                                                                           |
| leaves                  |                                                                             | Index - 0: fancy graphics texture, 1: fast graphics texture               |
| lever                   |                                                                             |                                                                           |
| lilypad                 |                                                                             |                                                                           |
| liquid                  |                                                                             |                                                                           |
| mushroom                | The plant                                                                   |                                                                           |
| mushroom_block          |                                                                             |                                                                           |
| pane                    | Iron Bar, glass pane, stained glass pane                                    | Glass panes - Index - 0: top texture, 1: front texture                    |
| rail                    |                                                                             |                                                                           |
| redstone_lamp           |                                                                             |                                                                           |
| redstone_torch          |                                                                             |                                                                           |
| reed                    |                                                                             |                                                                           |
| rotating                | Log, pillar etc.                                                            | Index - 0 & 1: bottom, top. 2: side                                       |
| sapling                 |                                                                             |                                                                           |
| sign                    |                                                                             |                                                                           |
| skull                   |                                                                             |                                                                           |
| slime_block             |                                                                             |                                                                           |
| snow                    |                                                                             |                                                                           |
| snow_layer              |                                                                             |                                                                           |
| sugar_cane              |                                                                             |                                                                           |
| tallgrass               |                                                                             |                                                                           |
| torch                   |                                                                             |                                                                           |
| trapdoor                |                                                                             |                                                                           |
| tripwire                |                                                                             |                                                                           |
| tripwire_hook           |                                                                             |                                                                           |
| vine                    |                                                                             |                                                                           |
| web                     |                                                                             |                                                                           |
| weighted_pressure_plate |                                                                             |                                                                           |
| chorus_plant            |                                                                             |                                                                           |
| chorus_flower           |                                                                             |                                                                           |
| end_rod                 |                                                                             |                                                                           |
|                         |                                                                             |                                                                           |

### Step Sounds (`stepSound`)
These are the valid sound types in Minecraft.

| Name   |
|--------|
| stone  |
| wood   |
| gravel |
| grass  |
| piston |
| metal  |
| glass  |
| cloth  |
| sand   |
| snow   |
| ladder |
| anvil  |

### Material (`material`)
These are the valid material types in Minecraft.

| Name           |
|----------------|
| air            |
| grass          |
| ground         |
| wood           |
| rock           |
| iron           |
| anvil          |
| water          |
| lava           |
| leaves         |
| plants         |
| vine           |
| sponge         |
| cloth          |
| fire           |
| sand           |
| circuits       |
| carpet         |
| glass          |
| redstone_light |
| tnt            |
| coral          |
| ice            |
| packed_ice     |
| snow           |
| crafted_snow   |
| cactus         |
| clay           |
| gourd          |
| dragon_egg     |
| portal         |
| cake           |
| web            |
| piston         |

### Creative Tabs (`creativeTab`)
These are all the valid creative tabs you can use in Minecraft.

| Name           |
|----------------|
| blocks         |
| buildingblocks |
| decorations    |
| redstone       |
| transport      |
| misc           |
| search         |
| food           |
| tools          |
| combat         |
| brewing        |
| materials      |
| inventory      |

### Sensitivity (`sensitivity`)
These are all the valid sensitivities used for Pressure Plates in Minecraft.

| Name       |
|------------|
| everything |
| mobs       |
| players    |


### File Structure
The structure of your `json` file is important for the file to be read correctly. Before you do anything with JsonBlocks I recommend you go to `json.org` and learn the syntax - this will be of great help. Anyways, the file need to be constructed of a single `Object`:

```json
{

}
```
Inside the `Object`, we need an `array` called `blocks` - exactly like that:
```json
{
    "blocks": [

    ]
}
```
Inside the `blocks` `array` is where all the blocks you create go:
```json
{
    "blocks": [
        {
            "property": "value"
        },
        {
            "property": true
        },
        {
            "property": false
        },
        {
            "property": ["ArrayElement0"]
        }
    ]
}
```

>__Tip__. Run your `json` file through [JsonLint](https://jsonlint.com) to make sure your `json` is valid.

### Examples
Here are some examples to get you going. 

>__Tip__. I suggest you read through a neb-created `json` if you have issues with generating the more advanced blocks, the grass block for example is a bit complex.

### Diamond Block
Say you want a Diamond Block in your game, without creating your own mod it's super simple with the **JsonBlocks** module from **NotEnoughBlocks**.

First off, we start by creating a new `json` in `config/notenoughblocks/json`, I'll just name mine `conquest32` as I'll be using a Conquest diamond block texture. Open the file, set up the structure as shown [here](#file-structure). Start up by creating a new `Object` in our `blocks` list:

```json
{
    "blocks": [
        {

        }
    ]
}
```

Give it a display name of Diamond Block

```json
{
    "blocks": [
        {
            "displayName": "Diamond Block"
        }
    ]
}
```

Set some properties...

```json
{
    "blocks": [
        {
            "displayName": "Diamond Block",
            "material": "iron",
            "stepSound": "metal",
            "creativeTab": "search",
            "beaconBase": true,
            "texture": "conquest/diamond_block"
        }
    ]
}
```

I'm pretty happy with that, let's save it and load up the game and see how it turned out.
>__Remember__ to save it in `minecraft/config/notenoughblocks/json/`

Fantastic, it turned out just like I wanted! See the [images](http://imgur.com/a/LfQuX) of it.

Now that's a really simple block, we didn't even specify the shape, NEB does it all for us. Let's go for something a bit more advanced, let's expand on this block and turn it into a fence block, add the `shape` property and set it equal to `fence`, also change it's name to `Diamond Block Fence` like so:

```json
{
    "blocks": [
        {
            "displayName": "Diamond Block Fence",
            "shape": "fence",
            "material": "iron",
            "stepSound": "metal",
            "creativeTab": "search",
            "beaconBase": true,
            "texture": "conquest/diamond_block"
        }
    ]
}
```

Great, load your game up and it should look like [this](http://imgur.com/a/cYa2A). Awesome, right? As you can tell, creating blocks is extremely easy. Play around with the different values and see what crazy stuff you can come up with!

>__Note__. Currently `drop` and `drops` are not yet implemented. They will be covered once they are!