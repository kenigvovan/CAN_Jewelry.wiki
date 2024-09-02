There are config settings which let you change buff values of gems, amount of sockets selected items can have, threshold for buff types, select from which blocks will rough gems drop.
* **pan_take_per_use** - how much pan take from ore (chunks) stack everytime <br>
* **gems_buffs** - dictionary with buff values for gems levels (1, 2, 3) <br>
* **buffNameToPossibleItem** - select which items can be encrusted with particular gems <br>
* **items_codes_with_socket_count_and_tiers** - dictionary (item code, array with ints which represent tiers of sockets for selected items)<br>
* **max_buff_values** - set max value for buff which player can get for selected stat from gems, other sources are not restricted
* **gems_drops_table** - let you change chances of gems drop or add them to some new blocks
-------------------------------------------------------------------------------------------------------------------------------------
### Just a small guide how to add sockets to some items:<br>
1. For selected item find out it's code
2. You'll need to find "canjewelry.json" file in ModConfig folder
3. In config file for "items_codes_with_socket_count_and_tiers" add new value
```
"swordz:zweihander-iron-*": [
      3,
      3
    ],
"swordz:zweihander-meteoriciron-*": [
      3,
      3
    ],
"swordz:zweihander-steel-*": [
      3,
      3,
      3
    ]
```
> [!NOTE]
> "swordz:zweihander-iron-*" is wildcard for all iron zweihanders (different grips are available in the mod)
if you would want to select iron zweihander with steel guard then it would be
> ```
> "swordz:zweihander-iron-steel-*": [
>      3,
>      3
>    ],
>```
>The second value [3, 3] means how many socket slots it will have and their tiers - here two slots with max steel sockets (3 tier)
4. Now available gem buff need to be connected to added items in "buffNameToPossibleItem".<br>
In this case fluorite had this list which already had zweihander and is using it as wildcard and will let you encrust fluorite.
```
 "fluorite": [
  "halberd",
  "mace",
  "spear",
  "rapier",
  "longsword",
  "zweihander",
  "messer",
  "falx",
  "cansimplenecklace",
  "cantiara",
  "ihammer",
  "tshammer",
  "biaxe",
  "tssword",
  "shammer",
  "hamb"
]
```
### But some items have the same code and differ only by attributes on them, for that situation you can use "custom_variants_sockets_tiers":

With tiara as example of such items, by default config has
```
{
  "ItemCode": "canjewelry:cantiara-normal-tiara",
  "AttributeKey": "carcassus",
  "SocketTiers": {
    "tinbronze": [
      1
    ],
    "bismuthbronze": [
      1
    ],
    "blackbronze": [
      1
    ],
    "gold": [
      1,
      1
    ],
    "silver": [
      1,
      1
    ],
    "iron": [
      1,
      1,
      1
    ],
    "meteoriciron": [
      1,
      2,
      1
    ],
    "steel": [
      1,
      2,
      1
    ]
  }
}
```
It means that items with code canjewelry:cantiara-normal-tiara will have amount of sockets and their tiers connected to "carcassus" value.
 [1, 2, 1] array means 3 sockets and two of them with tier 1 and 2 with tier 2.
> [!NOTE]
> "carcassus" value or any other attribute can be seen with pressed shift and hover over item with mouse

