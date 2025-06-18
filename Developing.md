Survival Rework adds several useful tools for developing the datapack
# Commands
## Config
To open the config, run the command `function survival_rework_jj:config`. In the config, you can toggle most of the mechanics added by the datapack, such as thirst, temperature, bleeding, bone breaks and debuffs during low HP. Crafts that are related to these mechanics will not be disabled (for example, when thirst is disabled, you can still craft flasks)

![config](https://github.com/JustJabka/Survival-Rework/blob/main/wiki/Commands/config.png?raw=true)

## Loot Tables
The datapack adds loot tables for all items added by Survival Rework, since you can't add custom items in the creative menu, you have to use loot tables.
You can get an item by running the following command `loot give @s loot survival_rework_jj:items/<item>`

![loot_tables](https://github.com/JustJabka/Survival-Rework/blob/main/wiki/Commands/loot.png?raw=true)

# Modify environment temperature
## Automatic generation
Get the biome files for which you want to generate the temperature (for example: `plains.json`, `desert.json`, `snowy_taiga.json`) and place them in the same directory as the [main.py](https://github.com/JustJabka/Survival-Rework/blob/main/main.py) file. Run the [main.py](https://github.com/JustJabka/Survival-Rework/blob/main/main.py) file, if everything went well, it will generate a `temperatures.mcfunction` file.
## Manual creation
Create a file with the extension `.mcfunction`, open it, then type the command to check the biome you want, and then return the temperature value set for the `survival_rework_jj` storage
```hs
# Example
# [0] - minimum temperature (midnight)
# [1] - maximum temperature (noon)
# The temperature in the array should be multiplied by 100, because the scoreboard can contain only integers, and by multiplying by 100 we leave the fractional part by removing the comma.
# In the plains min temperature is 15.5°C and max is 25.5°C
# In the desert min temperature is 33°C and max is 55°C
# In the snowy_taiga min temperature is -25°C and max is -15°C
execute if biome ~ ~ ~ minecraft:plains run return run data modify storage survival_rework_jj:main temperature set value [1550, 2550]
execute if biome ~ ~ ~ minecraft:desert run return run data modify storage survival_rework_jj:main temperature set value [3300, 5500]
execute if biome ~ ~ ~ minecraft:snowy_taiga run return run data modify storage survival_rework_jj:main temperature set value [-2500, -1500]
# etc...
```

##
Put the generated/created function in your datapack, then create the `survival_rework_jj` namespace and navigate to it, create the file `biome_temperature.json` in the `tags/function/` directory

Example of `biome_temperature.json`:
```json
{
    "replace": false,
    "values": [
        {
            "id": "my_namespace:path/to/function/temperatures"
        }
    ]
}
```

# Modify armor temperature
Create the `survival_rework_jj` namespace in your datapack and navigate to it, create the files `metal.json` and `warm.json` in the `tags/item/armor` directory

In `metal.json` you need to put armor made of some metal or other material that is a good thermal conductor

Example of `metal.json`:
```json
{
    "replace": false,
    "values": [
        "some_mod:copper_helmet",
        "some_mod:copper_chestplate",
        "some_mod:copper_leggings",
        "some_mod:copper_boots"
    ]
}
```

In `warm.json` you need to put armor, which is a good thermal isolator

Example of `warm.json`:
```json
{
    "replace": false,
    "values": [
        "minecraft:leather_helmet",
        "minecraft:leather_chestplate",
        "minecraft:leather_leggings",
        "minecraft:leather_boots"
    ]
}
```