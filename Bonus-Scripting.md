# Introduction
If you want to add your own bonuses, follow this guide to find out how.

# The array of bonuses!
Your bonuses will use `player_bonus_extra` and be applied at the end of battle. This is an array of *lightweight objects*, which is written like this:

```gml
player_bonus_extra[0] = {
    name : "Bonus Name",
    score : array_create(5, 0)
}
```

**Make sure all values in the** `player_bonus_extra` **array follow this convention, otherwise you will get errors!**

Each variable does something different.

* The `name` variable is the name of this bonus. You will use this to check for the bonus later.
* The `score` array holds all player information on the score achieved for this bonus. Starts at 0.

# Adding Bonuses during Gameplay

Add this function to your user_event1, user_event2, or user_event6 file:

```gml
#define bonus_increment_value(_bonus_name, _player, _added_score)
        with (obj_stage_main) {
	    for (var i = 0; i < array_length(player_bonus_default); i++) {
		if (string_lower(player_bonus_default[i].name) == string_lower(_bonus_name)) {
			if (_player == -1) {
				for (var j = 1; j < array_length(player_bonus_default[i].score); j++) {
					player_bonus_default[i].score[j] += _added_score;
				}
			}
			else {
				player_bonus_default[i].score[_player] += _added_score;
			}
			break;
		}
	}
```

Arguments:

* `_bonus_name`: The name of the bonus this will apply to.
* `_player`: The player index to add points for. Set to -1 to make this bonus apply to all players.
* `_added_score`: The score to add for this bonus. Can be negative.

Now, call this function at times you want the bonus to be counted for. Here's an example:

```gml
//user_event1.gml
taunt_bonus_checked = array_create(5, 0); //Need to be an array

//user_event2.gml
with (oPlayer) {
    if (other.taunt_bonus_checked[player] == 0 && attack = PS_TAUNT) {
        bonus_increment_value("Taunt Bonus", player, 10)
    }
}
```