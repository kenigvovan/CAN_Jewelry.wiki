**pan_take_per_use**- how much pan take from ore (chunks) stack everytime <br>
**gems_buffs** - dictionary with buff values for gems levels <br>
**buffNameToPossibleItem** - select which items can be encrusted with particular gems
**items_codes_with_socket_count_and_tiers** - dictionary (item code, array with ints which represent tiers of sockets for selected items)<br>
**max_buff_values** - set max value for buff which player can get for selected stat

**items_codes_with_socket_count** - dictionary, which state how many selected items can have encrusted sockets (Not used since ~0.2.8, items_codes_with_socket_count_and_tiers instead of that now)<br> 
-------------------------------------------------------------------------------------------------------------------------------------

Just a little guide what has been changed for zweihander from swordz:

in config file "canjewelry.json" in ModConfig folder in "items_codes_with_socket_count_and_tiers"
added new values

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
"swordz:zweihander-iron-*" are wildcard for all iron zweihanders (different grips are available in the mod)
if you would want to specify for example that iron zweihander with steel guard would be

```
"swordz:zweihander-iron-steel-*": [
      3,
      3
    ],
```

The second value [3, 3] states how many socket slots it will have and their tiers - here two slots with max steel sockets (3 tier)

Now available gem buff need to be connected to ^^ added items in "buffNameToPossibleItem", it is not quite well-thought-out
mechanism - just take part of item code and add to list.
In this case fluorite had this list:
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
so it already had zweihander and using it as wildcard and will let you encrust fluorite.

Now the same for "atgeir"

same logic for 
```
 "swordz:atgeir-iron": [
   3,
   3
 ],
 "swordz:atgeir-meteoriciron": [
   3,
   3
 ],
 "swordz:atgeir-steel": [
   3,
   3,
   3
 ]
```

but now adding "atgeir" to "fluorite" as well in "buffNameToPossibleItem"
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
      "hamb",
      "atgeir"
    ]
```