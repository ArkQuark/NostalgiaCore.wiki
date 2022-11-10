
# Achievement Events
## achievement.grant
## achievement.broadcast

# Tile Events
## tile.remove

# Time Events
## time.change

# Item Events
## item.drop

# Player Events
## player.equipment.change
## player.armor
## player.action
## player.pickup
## player.block.break
## player.block.break.spawn
## player.block.break.bypass
## player.block.break.invalid
## player.block.place
## player.block.place.spawn
## player.block.place.invalid
## player.block.place.bypass
## player.block.activate
## player.block.touch
## player.chat
## player.connect
## player.container.slot
## player.craft
## player.death
## player.drop
## player.equipment.change
## player.flying
## player.gamemode.change
## player.interact
### Data
> target - int
* 
> eid - int
*
> action
* Action ID. Hold: 1, Attack: 2, Exit Vehicle: 3
> targetentity
* Target Entity<eid?>
> entity
* Player instance
## player.join
## player.move
## player.offline.get
## player.offline.save
## player.respawn
## player.spawn
## player.teleport
## player.teleport.level
## player.quit


# Entity Events
## entity.add
## entity.animate
## entity.explosion
## entity.move
## entity.motion
## entity.animate
## entity.event
## entity.metadata
## entity.remove
## entity.metadata
## entity.health.change
## entity.event


# Block Events
## tile.container.slot
## tile.update

# Server Events
## server.chat
## server.debug
## server.noauthpacket.{$packet->pid()}


# Console Events
## console.command
## console.command.{$cmd}
## console.command.unknown
## console.check

# Ban Events
## api.ban.ip.check
## api.ban.check
## api.ban.whitelist.check

# Query Events
## query.update

# Other Events
## op.check
## mcinterface.read
## async.curl.get