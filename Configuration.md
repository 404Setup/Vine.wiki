> Vine fully supports hot reloading of configuration files. Modify it now and then reload it using the `/vinecfg` command. The configuration will take effect immediately.
>
> This document will guide you to open some options that have achieved the effect you want. In each class, only the value you need to adjust.

## Vanilla
> `vine.yml`
```yaml
feature:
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

## Optimization