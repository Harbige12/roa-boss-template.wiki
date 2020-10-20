# Introduction
So you have variables set in the INIT event, but now you want to move things around. Hopefully this page should teach you the basics of coding AI.

# Where to begin?
AI code can get rather complex, but think of it like setting up AI in a player's *ai_update.gml*.

To start, look at this example and study the AI patterns in user_event6.gml.

[[Tinker Knight|https://steamcommunity.com/sharedfiles/filedetails/?id=2261729730&tscn=1603141563]]

# The Sprites
Starting with the sprites, the sprites are automatically detected. Enemy sprites follow a specific naming pattern set in the INIT event.

Use the variable `sprite_name` to specify the enemy's sprite prefix. Then, after an underscore (_), the naming conventions follow the same pattern as a player. See this page for more info on that:

[[https://rivalsofaether.com/animation-names/|https://rivalsofaether.com/animation-names/]]

That means if `sprite_name` is equal to "myenemy" the idle sprite strip would be named "myenemy_idle".

These are absolutely required sprites for every enemy, otherwise you'll see the "X" sprite for the specified action.

When `enemy_class` is 0: //grounded

* idle
* walkturn
* jump
* land
* hurt

When `enemy_class` is 1: //aerial

* idle
* walkturn
* hurt

These will be used as a failsafe if something's wrong.

# The Code
AI code should go in the UPDATE event. Even with this in place, these should be taken into consideration:

* UPDATE code runs every frame regardless of attack, hitstun, hitstop/hitpause, committed attacks, and anything really.
* If you want to change the state, use the next_state variable. This is managed on its own and is used in place of `set_state()`.
* If you want to change the attack, use the next_attack variable. This is managed on its own and is used in place of `set_attack()`.
* Input is reset every frame, meaning that the "_down" input variables and "joy_pad_idle" will reset if these are set in one frame.
* The variable `ai_target` can be `noone` if no target is found, meaning code using this variable should have a failsafe if it doesn't exist.

Keeping this in mind, an easy way to handle AI code is to put any AI code under this block:

```gml
//in the UPDATE event
if (!committed && instance_exists(ai_target) && hitpause <= 0) {
    //AI code goes here
}
```

This will check if:
* The AI is not in a committed state
* The AI Target exists
* The AI is not in hitpause

Now it is up to the creator to make the AI. I don't know of any good AI tutorials, but if anyone recommends some good ones I'll put them here.