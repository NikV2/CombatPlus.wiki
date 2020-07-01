```yaml
# +----------------------------------------------------------------------------------------------+
# |                                                                                              |
# |                                           Combat Plus                                        |
# |                                                                                              |
# |                               Discord: https://discord.gg/m7j2Y9H                            |
# |                                                                                              |
# |                                           Author: Nik                                        |
# |                                                                                              |
# +----------------------------------------------------------------------------------------------+

settings:
  # Would you like the Plugin to Check for Updates on each Startup?
  check_for_updates: true
  # Would you like to receive additional information in-game when an Event gets triggered? (Debug)
  # This is very useful if you'd like to Report a bug to me via our Discord.
  developer_mode: false
combat:
  settings:
    # Would you like your server to use the Old PvP?
    old_pvp: true
    # Would you like to use 1.8 Sword Damages?
    old_weapon_damage: true
    # Would you like to use 1.8 Tool Damages?
    old_tool_damage: true
    # Would you like to use 1.8 Sharpness Damage?
    old_sharpness: true
    # Would you like to Disable Sweep Attacks?
    disable_sweep_attacks:
      enabled: true
      # Would you like to ignore cancelling the Sweep Attacks if
      # The Player's Item has the Enchantment: Sweeping Edge ?
      ignore_sweeping_edge: false
    # Would you like to prevent players from boosting themselves by using Arrows?
    disable_arrow_boost: true
    # Would you like to use 1.8 Regeneration?
    old_player_regen: true
    # Would you like players to get a Resistance and a Slowness Effect if they hold Right Click?
    sword_blocking:
      enabled: true
      ignore_shields: true
      cancel_sprinting: false
      effect: DAMAGE_RESISTANCE
      duration_ticks: 8
      amplifier: 0
      slow_duration_ticks: 8
      slow_amplifier: 2
    disabled_worlds:
    - example_world
golden_apple_cooldown:
  # Would you like Golden Apples to have a cooldown?
  # Cooldown in Seconds
  golden_apple:
    enabled: true
    cooldown: 10
    actionbar: true
  enchanted_golden_apple:
    enabled: true
    cooldown: 20
    actionbar: true
  disabled_worlds:
  - example_world
enderpearl_cooldown:
  # Would you like Ender Pearls to have a cooldown?
  # Cooldown in Seconds
  enabled: true
  cooldown: 10
  actionbar: true
  disabled_worlds:
  - example_world
# Would you like Fishing Rods to Knock back entities just like in 1.8?
knockback:
  fishing_rod:
    enabled: true
    cancel_dragging: true
# Would you like to Disable specific Items from being Crafted?
disabled_items:
  enabled: false
  items:
  - item_frame
  - armor_stand
# Would you like to Prevent players from Rotating Items inside Item Frames?
disable_item_frame_rotation:
  enabled: true
  disabled_worlds:
  - example_world
# Would you like to Prevent players from Using their Offhand?
disable_offhand:
  enabled: true
  disabled_worlds:
  - example_world
# Allow old or removed recipes once again !
recipes:
  #Adds back the Notch Apple Crafting
  enchanted_golden_apple: false
# General Combat Fixes
fixes:
  # Fixes - Improves Projectile Velocity
  projectile_fixer: true
# Custom stats for your players
custom:
  player_health:
    enabled: false
    max_health: 20
# Advanced Settings
# DO NOT TOUCH
# Unless you REALLY know what you're doing
advanced:
  settings:
    old_pvp:
      attack_speed: 24
    new_pvp:
      attack_speed: 4
    modifiers:
      netherite_sword: 1
      diamond_sword: 1
      golden_sword: 1
      iron_sword: 1
      stone_sword: 1
      wooden_sword: 1
      netherite_shovel: 0.5
      diamond_shovel: 0.5
      golden_shovel: 0.5
      iron_shovel: 0.5
      stone_shovel: 0.5
      wooden_shovel: 0.5
      netherite_axe: -2
      diamond_axe: -2
      golden_axe: -2
      iron_axe: -2
      stone_axe: -2
      wooden_axe: -2
      netherite_pickaxe: 1
      diamond_pickaxe: 1
      golden_pickaxe: 1
      iron_pickaxe: 1
      stone_pickaxe: 1
      wooden_pickaxe: 1
      netherite_hoe: 0
      diamond_hoe: 0
      golden_hoe: 0
      iron_hoe: 0
      stone_hoe: 0
      wooden_hoe: 0
    old_regen:
      frequency: 3
      amount: 1
      exhaustion: 3
    base_player_health: 20
    knockback:
      fishing_rod:
        damage: 0.01
```