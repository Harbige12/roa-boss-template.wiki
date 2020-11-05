# Introduction
This page will introduce some of the concepts for the stage part of the template.

# Variables
The stage has some variables to keep track of.

## Important
You can initialize these in user_event1.gml and edit them in user_event2.gml

Variable              | Description
--------------------  | -----------
`view_follow`           | A ds_list keeping track of the objects to keep in view. Use the ds_list functions to manage this variable.
`view_focus`           | An override to view_follow. If this value is not `noone`, the camera will only follow this object.
`end_battle`           | If true, the match will end and check which player has the most damage.
`end_battle_cooldown`           | A value greater than 0 will end the battle after this many frames have passed.
`lost_battle`           | If true, the match will count as a loss if `end_battle` is true.
`player_bonus_default_on`           | Default achievements will show if this is true. If false, default achievements will not show.
`player_bonus_extra`           | An array of lightweight objects that contains bonus data. See the associated page for more details.
`hud_healthbar_spr`           | The healthbar sprite. Only applies when the boss has health.
`hud_healthbar_back_spr`    | The healthbar sprite's back layer. Only applies when the boss has health.
`hud_bossbar_yoffset`    | The Y coordinate from the top of the screen to start drawing healthbars.
`hud_healthbar_yspacing`          | The padding space between each healthbar if there's more than one.
`hud_bossname_xoffset`          | The X Coordinate relative to the healthbar to draw the boss name.
`hud_bossname_yoffset`          | The Y Coordinate relative to the healthbar to draw the boss name.
`hud_percent_xoffset`          | The X Coordinate relative to the percent bar to draw the percent text.
`hud_percent_yoffset`          | The Y Coordinate relative to the percent bar to draw the percent text.
`enemy_health_hud_mode`          | 0 = Enemies show health on the HUD; 1 = Enemies show health on top of them; 2 = both; 3 = none
`active_enemy_timer_max`          | The maximum amount of time to show this enemy on the HUD. Only applies when `enemy_health_hud_mode` is 0 or 2.

## Less Important
These get managed on their own so there's really no need to change them.

Variable              | Description
--------------------  | -----------
`player_count`           | Number of valid players
`dead_players`           | Number of dead players
`end_battle`           | If true, the match will end and check which player has the most damage.
`active_bosses`           | A ds_list of active bosses.
`hard_mode`    | Uses is_aether_stage() to check if hard mode is enabled.
`the_end`    | True when the match ends right as the on-screen text says "GAME!"
`player_is_dead[player]`          | Check if the player in brackets is dead
`player_boss_hits[player]`          | Number of total damage against the boss this player has
`player_display_hits[player]`          | Same as above, but used to smoothly lerp the HUD's number for boss hits.
`dummy_player`          | If an AI is detected, this player is taken out of play and attached to a random enemy (for other AI to target)
`in_training`          | Set to true if training mode is detected. Lives will not count and the battle will hang at the end when in training mode.
`active_enemy`          | When set to true, this enemy is shown on the HUD. Only applies when `enemy_health_hud_mode` is 0 or 2.
`active_enemy_timer`          | The amount of time this enemy is shown on the HUD.

# Logic
In order to spawn an enemy correctly, this new #define has to be put somewhere in user_event1 or user_event2 to properly spawn the enemy:
```gml
#define create_enemy(spawn_x, spawn_y, enemyID)
var e = instance_create(spawn_x, spawn_y, "obj_stage_article", 6);
e.spawn_variables[0] = enemyID;
return e;
```

If you want to create an enemy at the start of the battle, create a stage marker in-game and spawn it like this (replace [marker_num] with your marker):

```gml
//(user_event1.gml)
create_enemy(get_marker_x([marker_num]), get_marker_y([marker_num]), [enemy_id]) //Replace enemy_id with the enemy ID you want.
```

If you want an enemy to spawn at a certain time, create a stage marker in-game and spawn it like this (replace [marker_num] with your marker):

```gml
//(user_event2.gml)
if (get_gameplay_time() == [YOUR_TIME]) //Replace with the time you want.
    create_enemy(get_marker_x([marker_num]), get_marker_y([marker_num]), [enemy_id]) //Replace enemy_id with the enemy ID you want.
```

When the enemy is killed, it doesn't end the match at all. This is for things like multi phase bosses and enemy rushes.

If you want to have the match end after defeating a boss, do this:

```gml
//(user_event6.gml), under DEATH event
obj_stage_main.end_battle = true //If you want it to end immediately
//OR
obj_stage_main.end_battle_cooldown = 60 //If you want it to end after 60 frames. Make sure this runs once.
```

How the boss battle will go is up to you. Get creative!