# Intoduction
This mod uses scripting on top of a standard config system to allow for insane levels of customazation  
While the normal config file is not extencive it should still be tooked it as it contains important features
 
normal configs: `config/SurvivalFlight.conf`  
scripting file: `config/SurvivalFlightScript.conf`

Note that any spacing used in the script is removed when loading so feel free to spam spaceee or not
### Available operations:

| Syntax | Operation |
| ----------- | :---------: |
| !Condition:value | NOT |
| (Condition; Condition:value; ..) | OR |
| [Condition; Condition:value; ..] | AND |
| {Condition; Condition:value; ..} | XOR |


### Available Conditions:

| Key | Description | Value |
| ----------- | ----------- | :---------: |
| level               | Minimum required player level |        int |
| hand                | Require item in main hand         |    ItemID |
| offhand             | Require item in off hand           |   ItemID |
| helm                | Require item as helmet |  ItemID |
| chest               | Require item as chestplate  | ItemID |
| legs                | Require item as leggings  | ItemID |
| boots               | Require item as boots   |ItemID |
| advancement         | Require advancement unlocked          |AdvancementID |
| effect              | Require potion effect                 |EffectID |
| food                | Minimum required food                 |float |
| health              | Minimum required heath                |float |
| height              | Minimum required player y height |     float |
| full_hp             | Require full health ||
| sprinting           | Require Sprinting ||
| blocking            | Require Blocking ||
| in_lava             | Require being in lava ||
| on_fire             | Require being on fire ||
| using              | Require using items ||
| wet             | Require being wet ||
| beacon | Require active beacon nerby ||

# Script Examples:
#### Player has to be on fire:
```
on_fire
```
#### Player has to hold feather in main hand:
```
hand:minecraft:feather
```
#### Player has to hold feather in either hand:
```
(hand:minecraft:feather; offhand:minecraft:feather)
```
#### Player can't hold feather in either hand:
```
!(hand:minecraft:feather; offhand:minecraft:feather)
```
#### The player cannot wear armor and can only fly bellow Y 64
```
[[helm:empty;chest:empty;legs:empty;boots:empty]; !height:65]
```
#### Requires a player do all of the following
- wear a creeper or dragon head
- wear a elytra or netherite chestplate
- wear any leggings
- wear no boots
- have gone to the end
- drink a strength potion
- be near a beacon
```
[
    (helm:minecraft:creeper_head;helm:minecraft:dragon_head);
    (
        chest:      elytra;
        chest:      minecraft:  netherite_chestplate
    );
    legs:           !minecraft:  empty;
    boots:          minecraft:  empty;
    effect:         strength;
    advancement:    end/root;
    beacon
]
```