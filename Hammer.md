The hammer enables you to break block as showed here:

<gif soon>

## Config

Each item can have own config, example:
```yml
items:
   my-item:
      type:
      - "hammer"
      # all options
      hammer:
         # here is hammer config
```

### Options: Blacklist blocks

Key: `blacklist`

List all types blocks that are NOT removed by the hammer.

Types listed [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

Example:
```yml
blacklist:
- "MOB_SPAWNER"
- "CHEST"
```