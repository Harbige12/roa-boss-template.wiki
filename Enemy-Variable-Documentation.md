# Introduction
This page contains most of the important variables in the enemy article.

# Gameplay Attributes, Animation Attributes, and Sound Attributes
These function the same as the player variables under the same category (for the most part). See this page for more info:
[[https://rivalsofaether.com/player-variables/|https://rivalsofaether.com/player-variables/]]

# Important
Variable              | Description
--------------------  | -----------
`enem_id`           | The enemy ID
`ignores_walls`    | If the enemy ignores walls.
`ignores_ground`          | If the enemy ignores the ground. `can_fall_through` is used for going through platforms already.
`physics_range`          | The range the enemy has to be inside of the view before it despawns.
`in_render`          | If the enemy is inside of the view and within the `physics_range`
`destroy_outside_render`          | If this is true, the enemy will be destroyed outside of the render range.
`spr_dir`          | The sprite direction
`is_free`          | Used instead of free to check if the enemy is grounded.
`team`          | The team associated with this enemy. Enemies with the same team value cannot attack each other. A value of -1 will make it friendly.
`can_target_players`        | If this enemy can target players.
`can_target_enemies`        | If this enemy can target other enemies.
`committed`        | If the enemy is in a state where it cannot be controlled.
`hitpoints_max`        | The number of hitpoints associated with this enemy. If this is 0, percent damage will be used.
`enemy_class`        | 0 = grounded enemy; 1 = aerial enemy. This changes the states a bit.
`destroyed`        | If this enemy is to be destroyed the next frame.
`multiplayer_damage_reduction`        | If the game is multiplayer, this enemy will reduce damage taken by 80% for two players, plus an extra 2% per players past 3.
`di_level`        | The level that this enemy will calculate DI. A range from 1 - 9, with 1 being dumb and 9 always perfectly DI-ing.

# Boss Attributes
Variable              | Description
--------------------  | -----------
`is_boss`           | If this enemy is a boss. Bosses have a big healthbar and the ability to use an intro.
`boss_intro_mode`    | 0 = no intro; 1 = has intro. Requires `done_intro` to be set to true to start the fight.
`show_healthbar`          | Shows the healthbar. Automatically shows if `done_intro` is set to 1. while it is false.
`done_intro`          | If the enemy is done its intro animation. Set this to true during its intro to start the battle.
`battle_state`          | 0 = intro; 1 = fight; 2 = death
`health_children`          | When the parent takes damage, its children will also take damage. If the children take damage, the parent will take damage.
`health_parent`          | The health parent object. This variable will be set automatically when `health_children`'s length > 0.

# AI Attributes
Variable              | Description
--------------------  | -----------
`player_controller`           | A range from 0 to 4. If greater than 0, the player number associated with this variable can control this enemy!
`is_ai`           | Normally is false, but is true if `player_controller` is greater than 0.
`ai_target`    | The object that the enemy is targeting.
`x_dist`          | The X distance from the enemy to the target object.
`y_dist`          | The Y distance from the enemy to the target object.
`target_dir`          | The direction the target is relative to the player.
`target_behavior`          | The target behavior, associated with the TR enum.
