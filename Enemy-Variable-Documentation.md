# Introduction
This page contains most of the important variables in the enemy article.

# Gameplay Attributes, Animation Attributes, and Sound Attributes
These function the same as the player variables under the same category (for the most part). See this page for more info:
[[https://rivalsofaether.com/player-variables/|https://rivalsofaether.com/player-variables/]]

# Important
Variable              | Description
--------------------  | -----------
`enem_id`           | The enemy ID
`state`           | The current state. Same as the player state values.
`next_state`           | The state to transition to next frame. Set this value instead of 'state' to properly change the state.
`can_fallthrough`    | If the enemy falls through platforms.
`ignores_walls`    | If the enemy ignores walls.
`ignores_ground`          | If the enemy ignores the ground. `can_fall_through` is used for going through platforms already.
`physics_range`          | The range the enemy has to be inside of the view before it despawns.
`in_render`          | If the enemy is inside of the view and within the `physics_range`
`destroy_outside_render`          | If this is true, the enemy will be destroyed outside of the render range.
`spr_dir`          | The sprite direction
`horiz_col`          | True if collided with a wall.
`vert_col`          | True if collided with the ground.
`is_free`          | Used instead of free to check if the enemy is grounded.
`grav`          | The current gravity value.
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

# Character Attributes
Variable              | Description
--------------------  | -----------
`char_height`           | The height of this enemy.
`char_name`    | The name of this enemy.
`sprite_name`           | The prefix for the sprites belonging to this enemy.
`char_icon`    | The icon for this enemy to display on the HUD. Only applies if the stage's `enemy_health_hud_mode` is 0 or 2.
`char_arrow`           | The arrow graphic associated with this sprite. Only applies if the stage's `enemy_health_hud_mode` is 1 or 2.
`char_healthbar`          | The healthbar graphic associated with this sprite. Only applies if the stage's `enemy_health_hud_mode` is 1 or 2.
`char_hud_color`          | The color associated with the HUD elements of this enemy.
`target_dir`          | The direction the target is relative to the player.

# Damage Attributes
Variable              | Description
--------------------  | -----------
`hit_id`           | The hitbox that just hit this enemy.
`last_hitbox`           | The last hitbox that hit this enemy.
`percent`    | The percent value of this enemy's total taken damage. If this is greater than `hitpoints_max`, the enemy will die. The enemy will not automatically die if `hitpoints_max` is 0.
`orig_knock`    | The enemy knockback power when hit by an attack.
`dumb_di_mult`           | The DI Multiplier when hit by an attack.
`has_hit`          | If the enemy hit something
`has_hit_en`          | If the enemy hit its target
`invincible`          | A timer that counts down. If this value is greater than 0, the enemy is invincible.
`invince_type`          | Invincible to: 0 = all; 1 = physical attacks; 2 = projectile attacks
`old_hsp`          | The old hsp value
`old_vsp`          | The old vsp value

# Attack Attributes
The attack indexes all have variables. They follow the same naming principle as attack grid and hitbox grid indexes, only they are lowercase. So `AG_WINDOW_TYPE` would be `ag_window_type[window]`, and `HG_TYPE` would be `hg_type[hbox_num]`.
**NOTE: These should be used in place of the `get_attack_value()`, `get_window_value()`, and `get_hitbox_value()` functions as these will not work.**

Variable              | Description
--------------------  | -----------
`attack`           | The current attack index, or the last attack used.
`next_attack`           | The attack to transition to next frame. Set this value to an attack index to start an attack.
`window`           | The current attack window.
`window_timer`    | The current attack window time.
`super_armor`    | If true, the enemy has super armor.
`was_parried`           | If the current attack was parried
`move_cooldown[attack]`          | How long the move is on cooldown for.

# Input Attributes
These function the same as the player input variables (including `joy_pad_idle` and `joy_dir`). See this page for more info:
[[https://rivalsofaether.com/input-names/|https://rivalsofaether.com/input-names/]].
Use these variables to automatically move the enemy. It works a little like `ai_update.gml` in a player.