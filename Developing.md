Survival Rework adds several useful tools for developing the datapack
# Commands
## Config
To open the config, run the command `function survival_rework:config`. In the config, you can toggle most of the mechanics added by the datapack, such as thirst, temperature, bleeding, bone breaks and debuffs during low HP. Crafts that are related to these mechanics will not be disabled (for example, when thirst is disabled, you can still craft flasks)

![config](https://github.com/JustJabka/Survival-Rework/blob/main/wiki/Commands/config.png?raw=true)

## Loot Tables
The datapack adds loot tables for all items added by Survival Rework, since you can't add custom items in the creative menu, you have to use loot tables.
You can get an item by running the following command `loot give @s loot survival_rework:items/<item>`

![loot_tables](https://github.com/JustJabka/Survival-Rework/blob/main/wiki/Commands/loot.png?raw=true)

# Modify environment temperature
## Automatic generation
Get the biome files for which you want to generate the temperature (for example: `plains.json`, `desert.json`, `snowy_taiga.json`) and place them in the same directory as the [main.py](https://github.com/JustJabka/Survival-Rework/blob/main/main.py) file. Run the [main.py](https://github.com/JustJabka/Survival-Rework/blob/main/main.py) file, if everything went well, it will generate a `temperatures.mcfunction` file.
## Manual creation
Create a file with the extension `.mcfunction`, open it, then type the command to check the biome you want, and then return the temperature value set for the `survival_rework` storage
```mcfunction
# Example
# [0] - minimum temperature (midnight)
# [1] - maximum temperature (noon)
# The temperature in the array should be multiplied by 100, because the scoreboard can contain only integers, and by multiplying by 100 we leave the fractional part by removing the comma.
# In the plains min temperature is 15.5°C and max is 25.5°C
# In the desert min temperature is 33°C and max is 55°C
# In the snowy_taiga min temperature is -25°C and max is -15°C
execute if biome ~ ~ ~ minecraft:plains run return run data modify storage survival_rework:main temperature set value [1550, 2550]
execute if biome ~ ~ ~ minecraft:desert run return run data modify storage survival_rework:main temperature set value [3300, 5500]
execute if biome ~ ~ ~ minecraft:snowy_taiga run return run data modify storage survival_rework:main temperature set value [-2500, -1500]
# etc...
```

##
Put the generated/created function in your datapack, then create the `survival_rework` namespace and navigate to it, create the file `biome_temperature.json` in the `tags/function/` directory

Example of `biome_temperature.json`:
```json
{
    "values": [
        "my_namespace:path/to/function/temperatures"
    ]
}
```

# Modify armor temperature
Create the `survival_rework` namespace in your datapack and navigate to it, create the files `metal.json` and `warm.json` in the `tags/item/armor` directory

In `metal.json` you need to put armor made of some metal or other material that is a good thermal conductor

Example of `metal.json`:
```json
{
    "values": [
        "minecraft:copper_helmet",
        "minecraft:copper_chestplate",
        "minecraft:copper_leggings",
        "minecraft:copper_boots"
    ]
}
```

In `warm.json` you need to put armor, which is a good thermal isolator

Example of `warm.json`:
```json
{
    "values": [
        "minecraft:leather_helmet",
        "minecraft:leather_chestplate",
        "minecraft:leather_leggings",
        "minecraft:leather_boots"
    ]
}
```

# Modify block temperature
Create the `survival_rework` namespace in your datapack and navigate to it, then create the file `search.json` in the directory `tags/block/temperature/`. Now you need to create any of these files in the same directory: `warm.json`, `hot.json`, `extreme_high.json` for hot blocks and `cool.json`, `cold.json`, `extreme_low.json` for cold blocks.

| Temperature        | Temperature Change (°C) | Temperature Change (in score) |
| :----------------: | :---------------------: | :---------------------------: |
| Warm               | +10                     | +1000                         |
| Hot                | +20                     | +2000                         |
| Extreme high       | +30                     | +3000                         |
| Cool               | -10                     | -1000                         |
| Cold               | -20                     | -2000                         |
| Extreme low        | -30                     | -3000                         |

Example of `warm.json`:
```json
{
    "values": [
        "minecraft:torch",
        "minecraft:soul_torch",
        "minecraft:copper_torch",
        "#minecraft:lanterns",
        "minecraft:glowstone",
        "minecraft:shroomlight"
    ]
}
```

Example of `hot.json`:
```json
{
    "values": [
        "#minecraft:fire",
        "#minecraft:campfires"
    ]
}
```

Example of `extreme_high.json`:
```json
{
    "values": [
        "minecraft:lava",
        "minecraft:lava_cauldron",
        "minecraft:magma_block"
    ]
}
```

## Checking block states
If you need to check the block states of a certain block, for example, so that the furnace emits heat only when it is lit, then you need to add these blocks to `search.json`. Next, create a function in your datapack and add it to the `block_temperature` function tag (`survival_rework:tags/function/block_temperature.json`)

Example of `search.json`:
```json
{
    "values": [
        "minecraft:furnace",
        "minecraft:blast_furnace",
        "minecraft:smoker",
        "#minecraft:candle_cakes",
        "#minecraft:candles"
    ]
}
```

Example of `block_temperature.json`:
```json
{
    "values": [
        "my_namespace:path/to/function/blockstates"
    ]
}
```

Example of `blockstates.mcfunction`:
```mcfunction


# Furnace
# If the furnace is lit, add 20.0°C to the environment temperature.
execute store result score #temp main run fill 0 0 0 10 10 10 minecraft:air replace minecraft:furnace[lit=true] strict
execute if score #temp main matches 1.. run scoreboard players add #survival_rework.env_temperature main 2000

# Candles
# If the candles is lit, add 10.0°C to the environment temperature.
execute store result score #temp main run fill 0 0 0 10 10 10 minecraft:air replace #minecraft:candles[lit=true] strict
execute if score #temp main matches 1.. run scoreboard players add #survival_rework.env_temperature main 1000
```