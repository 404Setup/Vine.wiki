> Vine fully supports hot reloading of configuration files. Modify it now and then reload it using the `/vinecfg` command. The configuration will take effect immediately.
>
> This document will guide you to open some options that have achieved the effect you want. In each class, only the value you need to adjust.

## Vanilla
> `vine.yml`
```yaml
feature:
  # It is not recommended to enable this option, 
  # as paper's hopper is highly optimized and this 
  # option will undo some of the optimizations while 
  # restoring the vanilla behavior.
  vanilla-hopper: true
  zero-tick-plants: true
  dont-save-entity:
    primed-tnt: false
    falling-block: false
fix:
  anvil-drop:
    # This fix will attempt to prevent the bug in https://github.com/PaperMC/Folia/issues/217, 
    # it may cause some unexpected effects but should be harmless.
    enabled: true
```

> `paper-global.yml`
```yaml
block-updates:
  disable-chorus-plant-updates: false
  disable-mushroom-block-updates: false
  disable-noteblock-updates: false
  disable-tripwire-updates: false
misc:
  use-alternative-luck-formula: false
  use-dimension-type-for-custom-spawners: false
unsupported-settings:
  allow-headless-pistons: true
  allow-permanent-block-break-exploits: true
  allow-piston-duplication: true
  allow-tripwire-disarming-exploits: true
  allow-unsafe-end-portal-teleportation: true
```

> `paper-global-world.yml`
```yml
misc:
  # Do not modify this unless you know what you are doing! It may break some redstone logic and make your players complain.
  # See https://docs.papermc.io/paper/reference/world-configuration#misc_redstone_implementation
  redstone-implementation: VANILLA
chunks:
  # This is not a good idea, don't set it to 0 unless you really need it
  delay-chunk-unloads-by: 0s
entities:
  spawning:
    # EXTREMELY DANGEROUS OPTION!!!
    # It has been confirmed that using Fake Peace will cause very severe lag in Folia and LevelBukkit, untested in ShreddedPaper and Vine.
    count-all-mobs-for-spawning: true
unsupported-settings:
  fix-invulnerable-end-crystal-exploit: false
```

> `purpur.yml`
```yml
world-settings:
  default:
    settings:
      entity:
        shared-random: true
    mobs:
      villager:
        allow-trading: true
        lobotomize:
          enabled: true
          check-interval: 100
          wait-until-trade-locked: true
    gameplay-mechanics:
      player:
        allow-void-trading: true
```

> `pufferfish.yml`
```yml
dab:
  enabled: false
```

> `spigot.yml`
```yml
world-settings:
  default:
    entity-activation-range:
      misc: 0
    max-tnt-per-tick: 1000
```

## Optimization
> `vine.yml`
```yml
feature:
  vanilla-hopper: false
  flatten-triangular-distribution: true
  disable-spark: true
  zero-tick-plants: false
  dont-save-entity:
    primed-tnt: true
    falling-block: true
fix:
  nether-portal: false
  incorrect-bounce-logic: true
  explosion-breaks-item-frame-in-water: true
  anvil-drop:
    enabled: true
optimize:
  mob-re-pathfinding: true
  noise-generation: true
  minecart:
    enabled: true
    skipTickCount: 30
  zombie-search-and-destroy-turtle-egg:
    enabled: true
    percent-chance: 40
```

> `pufferfish.yml`
```yml
enable-suffocation-optimization: true
enable-async-mob-spawning: true
inactive-goal-selector-throttle: true
projectile:
  max-loads-per-tick: 10
  max-loads-per-projectile: 10
tps-catchup: true
enable-books: true
dab:
  enabled: true
  start-distance: 12
  max-tick-freq: 20
  activation-dist-mod: 8
  blacklisted-entities: []
misc:
  disable-method-profiler: true
allow-end-crystal-respawn: true
```