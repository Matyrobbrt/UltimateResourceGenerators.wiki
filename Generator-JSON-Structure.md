This page will explain the generator json structure. Properties that are marked with `*` are mandatory
* `produced_item`* : this represents the item that the generator will produce. (example: `"produced_item": "minecraft:stone"`)
* `produced_per_operation`: the amount of items that will be produced each time the generator is ready to produce an item. (defaults to `1`)
* `max_produced`: how many total items the generator can produce. If `-1` the amount of items that can be produced is infinite. (defaults to `-1`)
* `ticks_per_operation`: how many ticks the generator needs in order to produce one item. (defaults to `200`)
* `block_properties`: this object represents the properties of the generator __block__, and contains the following sub-properties: 
  - `strength`: the hardness and resistance of the block
  - `harvest_tool`: the harvest tool of the block; the vanilla options are: `axe`, `pickaxe`, `shovel`, `hoe`
  - `harvest_level`: the harvest level of the block; the vanilla ones are:
    * 0 -> wood, gold and bare hands
    * 1 -> stone
    * 2 -> iron
    * 3 -> diamond
    * 4 -> netherite
  - `requires_correct_tool_for_drops`: if `true`, the block will only drop if it is mined with the correct tool (it is **not** recommended to have this value set to true)
  - `no_occlusion`: if true, while rendering, Minecraft will know that this block is not solid
  - `material`: the material of the block, this is only used for the map colours. (defaults to `heavy_metal`; all the possible values can be seen [here](https://github.com/Matyrobbrt/UltimateResourceGenerators/blob/main/src/main/java/com/matyrobbrt/urg/registries/URGRegistries.java))
  - `light_level`: the light level emitted by the block
* `keep_inventory`: controls if the generator will keep its contents in the BlockItem when broken. (defaults to true)
* `block_item`: this object represents the properties of the generator __block item__, and contains the following sub-properties:
  - `stack_size`: the maximum stack size of the block item. (defaults to 64; cannot be bigger than 64)
* `tile_entity_renderer`: this object controls the tile entity render of the generator, and contains the following sub-properties:
  - `uses_default_renderer`: if true, the generator will render the produced item in the world (defaults to false)
  - `translation`: only if `uses_default_renderer` is true; an array of 2 doubles representing the position where the item will be rendered, relative to the block's right corner, in the north, at the first pixel. (defaults to `[ 0.5, 0.4, 0.5 ]`)
  - `scale`: only if `uses_default_renderer` is true; a float that is the scale of the rendered item. (defaults to 0.8)
* `fe_info`: this object controls the usage of FE, and contains the following sub-properties:
  - `uses_forge_energy`: if true, the generator will consume FE for generating items (defaults to false)
  - `fe_used_per_tick`: only if `uses_forge_energy` is true; how much FE the generator will use per tick (defaults to 30)
  - `fe_capacity`: only if `uses_forge_energy` is true; the energy buffer capacity of the generator (defaults to 10000)
  - `fe_transfer_rate`: only if `uses_forge_energy` is true; the amount of FE the generator can accept per tick (defaults to 130)
* `copy_from`: if this property is not empty, the generator will copy the properties of another generator whose registry name is the same as this field