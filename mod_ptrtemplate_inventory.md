The `Enchant[X]` column values are taken from `SpellItemEnchantment.dbc`.

|Column|Enchant  |
|------|---------|
|0     |Permanent|
|1     |Temporary|
|2     |Socket   |
|3     |Socket   |
|4     |Socket   |
|5     |Bonus    |
|6     |Prismatic|

|SlotID|SlotName        |
|------|----------------|
|0     |Head            |
|1     |Neck            |
|2     |Shoulder        |
|3     |Body            |
|4     |Chest           |
|5     |Waist           |
|6     |Legs            |
|7     |Feet            |
|8     |Wrist           |
|9     |Hand            |
|10    |Finger1         |
|11    |Finger2         |
|12    |Trinket1        |
|13    |Trinket2        |
|14    |Back            |
|15    |Main hand       |
|16    |Off hand        |
|17    |Ranged          |
|18    |Tabard          |
|>=150 |Ammo (Arbitrary)|

|SlotID |SlotName            |
|-------|--------------------|
|19-22  |Container Slots     |
|23-38  |Backpack Slots      |
|39-66  |Bank Slots          |
|67-73  |Bank Container Slots|
|74-85  |Buyback Slots       |
|86-117 |Keyring Slots       |
|118-149|Currency/Token Slots|

Buyback slots do not seem able to have items added.

Setting the bag ID of your item entry to a value higher than 4 will cause the item to go into the next available slot in the character's bags. If there are no available slots, the item will be sent to the player through the mail. Items added in this way *cannot* be enchanted through the enchant columns as of the writing of this segment. If items need to be enchanted, they need to be explicitly placed.

Labelled images: [Paper doll](https://user-images.githubusercontent.com/38561765/220542287-1e3239e9-dbc9-4063-93bf-9b9d384b8ecb.png), [bags](https://user-images.githubusercontent.com/38561765/220542236-a73963c4-ad68-4fa7-b051-4eed9c17cd81.png).