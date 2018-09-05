# Spigot - Properties

Here is listed all properties of the items and inventories files for the Spigot version of the plugin.

**Important Note:** You should never change the 

- [Items Reference](#items)
- [Inventories Reference](#inventories)

## Items

The items must always have at least two properties: the `id` and the `type`.

The `id` **must not** be changed, it has been defined by the developer and may be used in the code,
 allowing the plugin to identify this item amongst the others.

The `material` defines the type of the item, like `STICK` or `ANVIL`.
 A complete list can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) 
 in the `Field and Description` column.

The `displayname` sets the name of the item. You can use `&` color codes.

The `quantity` gives the quantity of the itemstack.

The `durability` sets the actual damages of the item.

The `hide_attributes` hides the attributes of the item.

The `enchantments` lists all the enchantments to apply to the item.
- Each enchantment is a JSON object in which there is two properties:
  - the `enchantment` defining the type of the Enchantment.
  A list of all EnchantmentTypes can be found
   [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)
  - the `level`, the level of the wanted enchantment

The `lore`, a list where a value is a line in the item's lore.

The `flags` list, used to apply flags to the item. A list of flags can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html) 

---

_The following may not be changed, like the `id` since they are used in the code:_

- `on_interact_right_click` is used to listen to a player's right click in the world.
- `on_interact_left_click` is used to listen to a player's left click in the world.
- `on_right_click` is used to listen to a player's right click on this item in an inventory.
- `on_left_click` is used to listen to a player's left click on this item in an inventory.
- `on_create` is used to listen the creation of this item, in the case where you want to do something special to this item.

## Inventories

An inventory must always have at least an `id` and `rows` defined.

The `id` **must not** be changed, it has been defined by the developer and may be used in the code,
 allowing the plugin to identify this inventory amongst the others.

The `rows` defines the number of rows this inventory will have.

The `title` sets the title of this inventory.

The `items` defines the content of the inventory:
- Each value is a JSON object with:
  - a `slot` in which put the item
  - an `id`, the one of a FileItem

---

_The following may not be changed, like the `id` since they are used in the code:_
- `on_inv_right_click` is used to listen to a right click on any item in this inventory (this behaviour may change later).
- `on_inv_left_click` is used to listen to a left click on any item in this inventory (this behaviour may change later).
- `on_create` is used to listen the creation of this inventory, in the case where you want to do something special to it.
