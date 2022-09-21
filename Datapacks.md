This page describes all the datadriven aspects of Stylish Occult and is mainly intended for modpack makers and advanced users.

## Block, Item, and Fluid Tags
#### **Runes Block Tag** 
Identifier: `stylish_occult:runes`.  
Contents: all rune blocks.  
Usage: used during generation of the `stylish_occult:runic_wall_feature` and by the `stylish_occult:stylish_occult_blackstone_processor`, and `stylish_occult:stylish_occult_sanctum_processor` structure processors.

#### **Corruptible Block Tag** 
Identifier: `stylish_occult:corruptible`.  
Contents: empty.  
Usage: used to explicitly mark blocks that can be corrupted by the flesh.

#### **Incorruptible Block Tag** 
Identifier: `stylish_occult:incorruptible`.  
Contents: `stylish_occult:runestone_altar_plate` and `stylish_occult:runestone_table`.  
Usage: used to make certain blocks incorruptible by the flesh.

#### **Flesh Block Tag** 
Identifier: `stylish_occult:flesh`.   
Contents: all flesh blocks.  

#### **Boulder Filler Block Tag** 
Identifier: `stylish_occult:boulder_filler`.    
Contents: `minecraft:gilded_blackstone`, `minecraft:magma_block`, and `stylish_occult:crystalline_blackstone`.  
Usage: used during generation of the `stylish_occult:boulder_feature` randomly in combination with `minecraft:blackstone` (in a ratio dictated by the `boulder_blackstone_chance` config option).

#### **Nether Grass Soil Block Tag** 
Identifier: `stylish_occult:nether_grass_soil`.    
Usage: list of blocks that `stylish_occult:nether_grass` and `stylish_occult:nether_fern` can be planted on. This list is added on top of the `minecraft:nylium`, `minecraft:soul_soil`, `minecraft:dirt` block tags and the `minecraft:farmland` block.

#### **Lava Demon Replaceable Block Tag** 
Identifier: `stylish_occult:lava_demon_replaceable`.   
Usage: list of blocks lava demons can replace when growing.

#### **Runic Wall Block Tag** 
Identifier: `stylish_occult:runic_wall`.    
Usage: used during generation of the `stylish_occult:runic_wall_feature` randomly in combination with runes from the `stylish_occult:runes` block tag. (in a ratio dictated by the `wall_rune_chance` config option).

#### **Common Top Soil Block Tag** 
Identifier: `c:top_soil`.   
Usage: contains blocks that generate on the surface of the world (such as grass or podzol) it is used to determine if a block can be changed to `stylish_occult:flesh_soil`.

#### **Common Heat Source Block Tag** 
Identifier: `c:heat_source`.  
Usage: contains all heat emitting blocks (fire, campfires, lava) (if the block has a `lit` property is must also be set to true), this is used by `stylish_occult:occult_cauldron` to determine if the stored blood should boil.

#### **Blood Fluid Tag** 
Identifier: `stylish_occult:blood`.  
Contents: `stylish_occult:blood` and `stylish_occult:flowing_blood`.  
Usage: control when the "underblood" shader should be applied.

#### **Runes Item Tag** 
Identifier: `stylish_occult:runes`.  
Contains: all rune items.

## Advancement Criteria
#### Exception Criterion 
Identifier: `stylish_occult:exception`.  
Used by advancements: `stylish_occult.occult.defuse` and `stylish_occult.occult.explode`  
Trigger: Triggered for all players near a runic error (both suppressed and not)  
Available conditions:  
- `ItemPredicate rune` the item of the rune that failed.
- `boolean defused` whether the error was suppressed or not.
- `double distance` distance in blocks from the failed rune to the player.
- `String exception` (optional) exception message to match.

#### Special Rune Trigger Criterion 
Identifier: `stylish_occult:special_rune_trigger`.  
Used by advancements: `stylish_occult.occult.craft`, `stylish_occult.occult.mine` and `stylish_occult.occult.place`  
Trigger: Triggered by some runes when they activate  
Available conditions:  
- `String rune` the name of the activated rune.
- `double distance` distance in blocks from the failed rune to the player.
- `boolean successful` the status of the operation (the run did not explode but did not performed its function)

#### Insight Criterion 
Identifier: `stylish_occult:insight`.  
Used by advancements: `stylish_occult.occult.madness`  
Trigger: Triggered every tick a player looks at a Eldritch Eye   
Available conditions:  
- `double value` number between 0.0 and 1.0, the required madness level.

#### Wake Demon Criterion 
Identifier: `stylish_occult:wake_demon`.   
Used by advancements: `stylish_occult.occult.wake`  
Trigger: Triggered when a player wakes a Magmatic Demon.  
Available conditions: N/A  

#### Scrape Flesh Criterion 
Identifier: `stylish_occult:scrape_flesh`.  
Used by advancements: `stylish_occult.occult.scrape`  
Trigger: Triggered when a player scrapes flesh from a Fleshy Stone with an Axe  
Available conditions: N/A  

#### Ascend Flesh Criterion 
Identifier: `stylish_occult:ascend`.  
Used by advancements: N/A  
Trigger: Triggered when flesh is ascended near a player.  
Available conditions:   
- `double distance` distance in blocks from the failed rune to the player.

#### Ritual Criterion 
Identifier: `stylish_occult:altar`.  
Used by advancements: N/A  
Trigger: Triggered when a ritual takes place near a player.   
Available conditions:   
- `ItemPredicate catalyst` the ritual catalyst item predicate.
- `ItemPredicate product` the ritual product item predicate.
- `double distance` distance in blocks from the failed rune to the player.

## Altar Rituals
Altar rituals need to be located in `data/stylish_occult/altar/` and have the following structure structure:
```json5
{
    // the amount of blood to consume
    "blood": 0,

    // the catalyst item (the one on the central pylon)
    "catalyst": "stylish_occult:lava_heart",

    // should the catalyst item be consumed?
    "consume": false,

    // ingredients on the outer pylon, tags are not allowed 
    "ingredients": [
        "minecraft:rotten_flesh",
        "minecraft:rotten_flesh",
        "minecraft:rotten_flesh",
        "minecraft:rotten_flesh",
        "minecraft:rotten_flesh",
        "minecraft:rotten_flesh",
        "minecraft:rotten_flesh",
        "minecraft:rotten_flesh"
    ],

    // the item that will be produced in this ritual
    "product": "stylish_occult:flesh",

    // the number of produced products
    "count": 2
}
```

- You can override an ritual provided by Stylish Ooccult (or other mods and datapacks) by providing an ritual with the same name.
- If you want to to completely delete an ritual provide an file containing only `{}` in its place.

## Patchouli Integration
Stylish Occult adds some new Patchouli components:

#### RuneIconComponent
Class: `net.darktree.stylishoccult.gui.patchouli.RuneIconComponent`.  
Function: renders a rune frame around an icon.  
Parameters:
- `String image` texture identifier to render
- `float scale` (optional) scale, defaults to `4`

#### RuneRecipeComponent
Class: `net.darktree.stylishoccult.gui.patchouli.RuneRecipeComponent`.  
Function: renders a altar recipe circle.  
Parameters:
- `int radius` radius, Stylish Occult always uses `24` here
- `String recipe` identifier of the altar recipe to render
- `float offset` (optional) rotation offset, defaults to `0`

#### RuneRecipeProcessor
Class: `net.darktree.stylishoccult.gui.patchouli.RuneRecipeProcessor`.  
Function: replaces `#blood#` with a droplet count for a recipe set in `recipe` variable.  

## Loot Tables
Q: Oh no why aren't there any loot tables??  
A: The loot tables are generated by the mod on the fly BUT you can still override them by defining a valid vanilla loot table for a block you want to to modify.  
