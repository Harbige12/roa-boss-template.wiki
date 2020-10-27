# Introduction
This page contains important information regarding attacks.

# Starting an attack
I tried to make attacks use the same indexes as a player's attack. That means the same functions will work on an enemy.
All attack settings go in the SET_ATTACK event. This event follows a strict template. See [[Creating user_event6.gml|Creating user_event6.gml]] for details on how to set it up.

*NOTE*: there are some indexes that won't work.

These attack indexes will not work:
* **AG_STRONG_CHARGE_WINDOW**

These window indexes will not work:
* **AG_WINDOW_HITPAUSE_FRAME**
* **AG_WINDOW_CANCEL_TYPE**
* **AG_WINDOW_CANCEL_FRAME**

# Hitboxes
Most, if not all hitbox values will work. There are a few things to keep in mind:

* The stage counts as a player. In fact it is player 5. That means hitbox groups greater than -1 will not hit again.
* That means all hitboxes should be in hitbox group -1.
* To achieve the same effect as a hitbox group, you can set HG_HIT_LOCKOUT to the lifetime of the hitbox.

To create a hitbox using the `create_hitbox` function, you need to make sure that there are `hit_owner` and `team` variables inside of the hitbox.
Something like this (replace [attack] and [hbox_num]):

```gml
var hitb = create_hitbox([attack], [hbox_num], round(x), round(y));
if not "hit_owner" in hitb hitb.hit_owner = id;
if not "team" in hitb hitb.team = team;
```

# Updating attacks
All attack update calls should go in the ATTACK_UPDATE function. It works similarly to a player's attack_update.gml, so the same code should apply.

If you want to make hard mode variations of an attack, you can reference `obj_stage_main.hard_mode` and change values accordingly.

# Changing values
The attack indexes all have variables. They follow the same naming principle as attack grid and hitbox grid indexes, only they are lowercase. So `AG_WINDOW_TYPE` would be `ag_window_type[window]`, and `HG_TYPE` would be `hg_type[hbox_num]`. **NOTE: These should be used in place of the get_attack_value, get_window_value, and get_hitbox_value` functions as these will not work.**

You can reference `obj_stage_main.hard_mode` here, too.

# Updating Hitboxes

Putting this code in the UPDATE or ANIMATION event will make sure that the hitbox always updates:

```gml
with asset_get("pHitBox") if "hit_owner" in self && hit_owner == other.id {
    //Put code here!
}
```

The `hit_owner` variable needs to be in the hitbox as described earlier.

# Reference

You can still use the Hitbox Helper tool on the RoA Website or RoABox to make your attacks. I tried to make it similar to player attacks for this reason.

[[Rivals Workshop Helper|https://github.com/dfornace/workshophelper]]

[[RoABox|https://fudgepop01.github.io/RoABox/]]