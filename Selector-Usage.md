For info about the selector expression syntax, go [here](https://github.com/TheShinyBunny/DPScriptVSC/wiki/Entity-Selectors)

After writing a selector as the start of a statement, you can use it as a target to minecraft commands that need a selector.

So if you have the following code:
```
tick {
  @a.kill()
}
```
The output will be `kill @a`.

## Selector Commands

Selector commands are used by accessing the selector with a dot, like the /kill example above.

Additionally, a dot after a selector can access an objective to change its value for that entity. More info in Objectives.

### Command Reference

#### effect()

`effect(effect: TieredEffect, duration?: Duration, hide?: 'hide')`
* Gives the specified effect to the entity/s.
* `effect`: The effect ID + tier to give. Written in the format of <effectId> [tier]. The tier can be an integer or a roman number. (Examples: jump_boost II, regeneration, haste IV, etc.)
* `duration`: The duration to give the effect for. A duration expression is any combination of integer+time unit. (Examples: 10s, 2m 40s, 2h 5m, 3d 4h 10m, 400t). The time units dont have to be adjacent to the number.
* `hide`: Simply add the 'hide' keyword to hide the effect particles.
* Example:
```
@a.effect(speed II, 30s, hide) // => /effect give @a speed 30 1 true
```
#### gamemode

`gamemode = <gamemodeId>`
* Changes the gamemode of the player
* `gamemodeId`: A gamemode ID can be the identifier of the gamemode or its index (survival = 0, creative = 1, adventure = 2, spectator = 3)
* Example:
```
@a.gamemode = 0 // => /gamemode survival @a
```