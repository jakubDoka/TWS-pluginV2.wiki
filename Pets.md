# Pets

Pets are cosmetic that is used show of layers activity or donation. To customize overwrite the `pets.json`, you can find
 in `mindustry-server\config\mods\The_Worst\config`. Plugin should have already generated something like this: 
```json
{
    "pets":[
        {
            "acceleration":0.3,
            "maxSpeed":7.0,
            "attraction":1.0,
            "trailName":"fire",
            "name":"fire-pet",
            "weapon":"copperGun"
        }
    ]
}
```
First we go over less important ones *"acceleration", "maxSpeed" and attraction*.
```json
"acceleration":0.3,
"maxSpeed":7.0,
"attraction":1.0,
```
I cannot tell more about these the just play with them. They do affect movement of pet. Next is *"trailName"*.
```json
"trailName":"fire",
```
this property modifies the look of pet, if trail is invalid ugly error will show up, read just a beginning of a stacktrace 
witch will tell witch pet has invalid trail. The list of trails can be found 
[here](https://github.com/jakubDoka/TWS-pluginV2/wiki/Property-List#trail-effects).Realy important property is *"name"*.
```json
"name":"fire-pet",
```
You obviously want to use pet in game and name makes is easy. Pets are bounded to special ranks via *"pets"* property in
rank config, more about special ranks [here](https://github.com/jakubDoka/TWS-pluginV2/wiki/Special-Ranks#special-ranks),
so if you want to bound this pet to the donor rank you declare property in it like this:
```json
"pets":["fire-pet","fire-pet"]
```
This even ads 2 pets of this kind to the rank so 2 pets will spawn when player joins. Last and optional is *"weapon"*.
```json
"weapon":"copperGun"
```
Pet will be able to shoot with a weapon you specify. More about how to create weapon [here]().
