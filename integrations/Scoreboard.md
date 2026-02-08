Due to legacy reasons this mod has the ability to track players' grenade killcount using scoreboard. 

They are named as following:

```kotlin
enum class ModObjectives(val objectiveName: String) {
    KILLCOUNT_HEGRENADE("csgrenade_killcount_hegrenade"),
    KILLCOUNT_INCENDIARY("csgrenade_killcount_incendiary"),
    KILLCOUNT_MOLOTOV("csgrenade_killcount_molotov"),
    KILLCOUNT_FLASHBANG("csgrenade_killcount_flashbang"),
    KILLCOUNT_SMOKEGRENADE("csgrenade_killcount_smokegrenade"),
}
```
>No decoy?

I don't remember if we have a auto init system. If errors are encountered, you can use this command to init all objectives:

```bash
csgrenades scoreboard init
```
