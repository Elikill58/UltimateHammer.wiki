PS: If you are upgrading from v1, please remove old config.

# Items

Items are most important things in UltimateHammer. To create item, use :
```yml
items:
   my-item:
      enable: true
      # here all options of the item
```
If you want to remove item, you can just remove this section. To disable item and make all already-in-use tools, you can use `enable: false` or rename item. With this, the plugin will not run feature for them.

You can check examples [here](https://github.com/Elikill58/UltimateHammer/wiki/Configuration#final-item-example)

## Options: type

To add feature to an item, use option like that:
```yml
type:
- "some-type"
```
All types available (v2.0) :
- [[Axe]] : Destroy a complete tree
- [[Hammer]] : Break 3x3x1 blocks according to your vision
- [[Hoe]] : Automatically (re)plant seed
- [[Infinite]] : Keep item when dying

Check types wiki for all options of the specific type.

## Options for the item itself

To change the item, you can use:

| Config key | Description | Details |
| ---------- | ----------- | ------- |
| `material` | Use materials from [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) | Require |
| `amount` | Amount of item | Optional. Default: 1 |
| `custom_model_data` | Change the custom model data | Optional. Require 1.14 & more |
| `name` | Name of the item | Optional |
| `lore` | List of lines | Optional |
| `enchant` | Use enchants from [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html). For levels, use `"ENCHANT:lvl"` | Optional |
| `flags` | Use flags from [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html) | Optional |
| `unbreakable` | Set the item unbreakable | Optional. Default: false |
| `renameble` | Prevent item to be renamed | Optional. Default: true |

## Options for item management

When receiving the item, you can send a message with `message: "&eThis is the item <my item>"`

For the give permission, use `permission: "my.permission"`. If empty, everyone can use `/uh <item>` command.

## Final item example

1. Example with hammer:

```yml
enable: true
type:
- "hammer"
message: "&eThis is the &cUltimate Hammer"
permission: "tools.ultimatehammer"
material: DIAMOND_PICKAXE
amount: 5
name: "&cUltimate Hammer"
enchant:
- "DURABILITY:3"
lore:
- "&7Special tool"
- ""
- "&cHammer !"
flags:
- "HIDE_ENCHANTS"
custom_model_data: 10000
```
2. Example with type-specific option

To know which options are available, checks [types](https://github.com/Elikill58/UltimateHammer/wiki/Configuration#options-type)

(name for 1.16+)
```yml
enable: true
material: DIAMOND_PICKAXE
amount: 5
# Will be "Hoe 5x5"
name: "&x&0&0&d&0&0&c&lH&x&0&e&d&4&1&c&lo&x&2&a&d&c&3&d&le &x&3&8&e&0&4&e&l5&x&4&6&e&4&5&e&lx&x&5&4&e&8&6&f&l5"
type:
- "hoe"
hoe:
   size: 5 # hoe will manage 5x5 plants
```