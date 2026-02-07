# Configuration
In version `1.2.*` or later, you can customize this mod's behavior via [Forge's server side config](https://docs.minecraftforge.net/en/1.20.1/misc/config/#registering-a-configuration).

Config file for this mod is named `csgrenade-server.toml` under `saves/<save name>/serverconfig` folder

Below is the default one
```toml
#Configs for Counter Strike Grenade
#Configs are separated into different scopes based on the type of grenade
#Should grenade entities fly through barrier block?
ignore_barrier_block = true
#Throw cooldown, in milliseconds
#Range: 0 ~ 60000
grenade_throw_cooldown = 1000
#Throw speed when using primary button (left click by default)
#Range: 0.0 ~ 10.0
throw_speed_strong = 1.3
#Throw speed when using secondary button (right click by default)
#Range: 0.0 ~ 10.0
throw_speed_weak = 0.4
#Throw speed when using holding both button at the same time
#Range: 0.0 ~ 10.0
throw_speed_moderate = 1.0
#Range: 0.0 ~ 10.0
player_speed_factor_strong = 1.3
#Range: 0.0 ~ 10.0
player_speed_factor_weak = 0.5
#Transient time for throw type, in milliseconds
#Range: 0 ~ 60000
throw_type_transient_time = 1000
#Range: 0.0 ~ 1.0
fov_effect_amount = 0.12
#Damage living entities other than player
damage_non_player_entity = true
#The color of the grenade trajectory preview line, in #RRGGBB hex format.
trajectory_preview_color = "#FFFFFF"

[SmokeGrenade]
	#Smoke radius, in block
	#Range: 2 ~ 10
	smoke_radius = 6
	#Range: 0 ~ 10000
	fuse_time_after_landing = 500
	#Range: 0 ~ 60000
	smoke_lifetime = 20000
	#Range: 0 ~ 10000
	time_before_regenerate = 1000
	#Range: 0 ~ 10000
	regeneration_time = 3000
	#Range: 0 ~ 100
	smoke_max_falling_height = 8
	#The radius of smoke cleared by a passing arrow, in blocks.
	#Range: 0.1 ~ 10.0
	arrow_clear_range = 1.2
	#The radius of smoke cleared by a passing bullet (e.g. from Tacz), in blocks.
	#Range: 0.1 ~ 10.0
	bullet_clear_range = 1.0

[HEGrenade]
	#HE grenade's damage follow a linear decay function
	#Range: 0.0 ~ 100.0
	base_damage = 30.0
	#Range: 0.0 ~ 100.0
	damage_range = 5.0
	#Range: 0.0 ~ 100.0
	head_damage_boost = 1.5
	#Allowed Values: NEVER, NOT_IN_TEAM, ALWAYS
	causeDamageToOwner = "ALWAYS"
	#Fuse time before explosion, in milliseconds
	#Range: 0 ~ 10000
	fuseTime = 2000

[FireGrenade]
	#Range: 0 ~ 100
	fire_range = 6
	#Lifetime of the fire, in milliseconds
	#Range: 0 ~ 100000
	lifetime = 7000
	#Fuse time before air explode, in milliseconds
	#Range: 0 ~ 100000
	fuse_time = 2000
	#Range: 0 ~ 100
	fire_extinguish_range = 6
	#Range: 0 ~ 100
	fire_max_spread_downward = 10
	#Range: 0.0 ~ 100.0
	damage = 3.0
	#In what time should fire damage reach its maximum damage (linearly)
	#Range: 0 ~ 100000
	damage_increase_time = 2000
	#Allowed Values: NEVER, NOT_IN_TEAM, ALWAYS
	causeDamageToOwner = "ALWAYS"

[Flashbang]
	#The maximum distance at which the flashbang has a significant effect.
	#Range: 1.0 ~ 256.0
	effectiveRange = 64.0
	#Fuse time from throw to detonation, in milliseconds.
	#Range: 0 ~ 10000
	fuseTime = 1600
	#Maximum total blindness duration (at point-blank, direct view), in seconds.
	#Range: 0.0 ~ 30.0
	maxDuration = 5.0
	#Minimum total blindness duration (when fully facing away), in seconds.
	#Range: 0.0 ~ 10.0
	minDuration = 0.25
	#Controls the curve of how the effect fades with distance. 1.0 is linear, >1.0 is steeper falloff at range (stronger close up).
	#Range: 0.5 ~ 5.0
	distanceDecayExponent = 2.0
```

