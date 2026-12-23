# Changelog

## Next release
- Updated to MCreator 2026.3
- Added support for Bukkit UI
- Added support for local and global session scopes for blockstate, entity, itemstack, logic, number and string variable
  types
- Added support for new itemstack procedure blocks: Compare items, Can item be hurt by, Can item break block, Check item
  rarity, Empty item stack, Get
  item cooldown, Has item cooldown, Set item cooldown, Set item damages, Is item damaged, Is item damageable, Get item
  damage, Get item max damage, Get food value, Get saturation value, Is itemstack empty, Item entity to itemstack,
  Itemstack to item
- Added support for new block and blockstates procedure blocks: Is fluid, Is block water loggable, Remove block, Remove
  block and drop, Block item to item, blockstates from dependency,
- Added damage type procedure blocks: Damage source from type, Damage source from type and causing entity, Damage source
  from type with direct entity and causing entity, Damage source get direct entity, Damage source get causing entity,
  Damage source get food exhaustion, Damage source is indirect, Is damage equal to, Damage source scales with difficulty
- Added entity procedure blocks: Deal damage to entity, Add food exhaustion to entity, Add recipe to player, Get attack
  cooldown of player
- Added misc procedure blocks: Print text, Print in console
- [Bugfix] Custom commands using a permission level caused a build error
- [Bugfix #1] Improve handling of itemstacks
- [Bugfix #1] Some combinations of procedure blocks could cause a build error

## 1.3
- Updated to MCreator 2026.2
- Updated to Paper 26.1.2

## 1.2
- Added support for custom enchantments (partial support)
- Added support for has item enchantment procedure block
- [Bugfix] Global triggers could not be used in most cases
- [Bugfix] Fix many procedure block build errors
- Other minor bug fixes and improvements

## 1.1.1
- Updated to MCreator 2026.1 (2026.1.13616)

## 1.1
- Added command arguments support (Brigadier)

## 1.0
* Initial release