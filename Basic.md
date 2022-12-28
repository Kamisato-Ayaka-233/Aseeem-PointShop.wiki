## How to use

After joining the server, press O or F3 to open the menu, or say `!aps`/`/aps` in chatbox to open the menu, or type `aseeem_ps` in console to open the menu.

-----

## Add an item

_Item Manager is planned._

Do You want to add an item to shop?  
You don't need to shut down your server. Just open the <YOUR SERVER>/garrysmod/data/items.json and append the following contents:

```
    ,{
        "expires": false,
        "equipable": true,
        "class": "you_want_to_add_an_item_class",
        "show_mdl": "models/props_foliage/tree_poplar_01.mdl",
        "pro_price": 114,
        "name": "your new item's name",
        "adjustable": false,
        "data": [],
        "disposable": false,
        "type": "type_of_your_new_item",
        "price": 228,
        "purchasable": true,
        "description": "What do you want to write something here?"
    }
```

* `expires` It is invalid, but please keep it be false.
* `equipable` For most items, players can equip them, unless you want it's similar to collectibles.
* `class` You can write whatever you like, just make sure it's unique among all items.
* `show_mdl`/`show_pic`/`show_txt` All of them are item icon, they are Model, Material and Text.
* `price` Just price.
* `pro_price` It still is price, but it's for more valuable points.
* `name` Name of the item.
* `adjustable` It's a little complicated, depending on type of the item whether support it or not. Please check [[Item types|#Item types]].
* `data` Depending on what type of the item want need. Please check [[Item types|#Item types]].
* `disposable` If it's true, when its owner is going to equip/use the item, amount of the item in the player's inventory will decrease.
* `type` See [[Item types|#Item types]], fill class name of type.
* `purchasable` If it's false, shop won't show it.
* `description` Desribe your new item.

If your SRCDS isn't opened, just open it, otherwise type "aseeem_ps_refresh_items" command in SRCDS console.

## Item types
