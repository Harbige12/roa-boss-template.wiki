# Introduction
This is a good starting point for enemy creation.

user_event6.gml contains all scripting logic for enemies. Unlike the other user_event files, this one follows a very strict template.

# The code
Let's look at the template file in this repository.

## Enums
Enums are a special type of variable that associates an integer value with a word. They are meant to make the code more readable. They look like this:

```
enum ENUM {
VALUE1,
VALUE2,
//etc...
}
```

To get an enum value, you type the name of the enum first, then the value inside of the enum (i.e. ENUM.VALUE) The value cannot have spaces, special characters, or a number at the start of the value.

To start, here are the enums in this template:

* EN
    * This enum handles the enemy ID. Each enemy has an unique ID associated with it. Add an enemy ID here for every enemy that appears in the boss stage, these will be used later.

* TR
    * This enum handles the targeting behavior. The values in this enum are used for the enemy's `target_behavior` variable. Each value does something different. *Please do not edit this enum.*
        * **NEAR**: Targets the nearest player.
        * **FAR**: Targets the furthest player.
        * **RANDOM**: Targets a random player.
        * **LOW**: Targets the player with the lowest percent.
        * **HIGH**: Targets the player with the highest percent.
        * **CUSTOM**: Allows for custom targeting, but it needs to be coded.

* EN_EVENT
    * This enum is for each event called as an argument in user_event6.gml, that argument being the `art_event` variable. Each value is called differently. *Absolutely do not edit this enum.** 
        * **INIT**: Variable initialization.
        * **ANIMATION**: Animation calls. Called after UPDATE.
        * **PRE_DRAW**: Draw calls behind the sprite.
        * **POST_DRAW**: Draw calls in front of the sprite.
        * **UPDATE**: Called every frame.
        * **DEATH**: Called every frame when the enemy is dead.
        * **SET_ATTACK**: Attack code. This also follows a strict template, look below for details!
        * **ATTACK_UPDATE**: Called every frame during an attack.
        * **GOT_HIT**: Called when the enemy gets hit.
        * **GOT_PARRIED**: Called when the enemy gets parried.
        * **HIT_PLAYER**: Called when the enemy hits a player.
        * **PARRY**: Called when the enemy parries a player. (Unfinished)

## The switch statement
Everything runs inside of a switch statement that goes as follows:
```
switch (enem_id) {
    case EN.YOUR_ENEMY_1:
        switch (art_event) {
        	case EN_EVENT.[EVENT]:
        		//Put all event related functions here
        	break;
        }
    break;
}
```
Each enemy ID comes from the EN enum and each enemy ID case comes has another switch statement for each event. *Every enemy should follow this template.*

## The SET_ATTACK event
Due to the way Rivals handles attacks, I had to cheat it a bit. Each attack comes from the main stage object, but different enemies can have different attacks with the same index! So that means two enemies can have an AT_JAB attack index, and each enemy gains 50 attacks. Tons of possibilities!

This event follows a specific template, too:
```
//...
case EN_EVENT.SET_ATTACK:
                with (obj_stage_main) {
                	switch (other.attack) {
                		case AT_JAB:
                			//Put attack data here!
                		break
                	}
                }
            break;
//...
```

There are limitations to this method. Se the associated page for more info.

# Conclusion
This covers most of user_event6.gml. Look at other pages for info on how to make an enemy.