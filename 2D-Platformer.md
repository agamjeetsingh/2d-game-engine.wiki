The example GIF on the README is my best attempt at recreating Celeste (a 2D platformer). This wiki page presents a very detailed (WIP) documentation about its features.

## Movement

### Basics

You can move left/right by pressing A/D. Press the space bar to jump and press L to use the dash ability (more on both of these below). All key-binds can be configured in `PlayerInputHandler.h`.

### Left/Right movement

When on ground, the player's acceleration when it starts moving is `Player::RUN_ACCELERATION = 1000` and the maximum velocity is `Player::WALK_SPEED = 90`. When the player stops moving, the deacceleration applied is also `Player::RUN_ACCELERATION`. When the player is in the air, a multiplier `Player::AIR_MULTIPLIER = 0.65` is applied to the acceleration and deacceleration but maximum speed stays the same.

### Jumping

The height achieved by a player jump is determined by how long the space bar was held for. Player's vertical velocity during a jump is constant: `Player::JUMP_SPEED = -105`. The player maintains this velocity until `min(t, Player::VARIABLE_JUMP_TIME = 0.2)` seconds where `t` is the number of seconds after which the player releases the space bar key. Also, when the player is falling back down, and their vertical velocity is less than or equal to `Player::HALF_GRAVITY_THRESHOLD = 40`, the acceleration due to gravity is halfed. This makes the jump last longer. Also, jumping gives a horizontal velocity increase of `Player::JUMP_HORIZONTAL_BOOST = 40` in the direction the player is moving in.

Holding the space bar key does not make you jump multiple times. You have to release it and then press again to jump.

#### Input Buffering and Coyote Time

The player is allowed to jump for `Player::JUMP_GRACE_COYOTE_TIME = 0.1` seconds after the player is no longer on ground. This is famously called Coyote time and it makes platformers feel more forgiving to minor player mistakes or system lag. Also, if the player presses the jump key when the player is not on ground, the game will remember this input for `Player::JUMP_GRACE_BUFFER_TIME = 0.2` seconds and make the player jump if they land within this time frame.

### Dashing

Dashing is a special ability that the player can use which gives them a short but powerful burst of speed. A player can dash in the 8 cardinal directions: Up, Upper right, Right, Lower right, Down, Lower left, Left and Upper left. These can be done by pressing one or more of the WASD keys where W means up, D means right, S means down and A means left.

When a player dashes, their overall speed is set to `Player::DASH_SPEED = 240` in the direction of the dash, unless it was already higher the moment the dash begins, in which case it is left untouched. The player's y velocity is reset just before the dash (even if it is a horizontal left/right dash) and the player doesn't experience any gravity for the duration of the dash. The player's dash lasts for `Player::DASH_SPEED_TIME = 0.2` seconds.

A player's ability to dash is restored once they touch ground. This means that a player can only dash once mid-air (without the help of other objects such as dash crystals, more on this below). 

Holding the dash button does not make you dash multiple times. You have to release the dash key to dash again. Additionally, there is a cooldown on dashing: `Player::DASH_COOLDOWN_TIME = 0.25` seconds.

#### Determining the direction of dash

The direction is determined as follows:
1. First, the vertical intended direction is obtained. It is simple if one or none of the up and bottom keys are being pressed. But if both are pressed, the most recent press wins.
2. Similarly, the horizontal intended direction is obtained by breaking the tie between left/right keys with the most recent press.
3. Then these two directions are combined to give the final direction. For example: Up + Right -> Upper right. None + Left -> Left. If no direction key is pressed, then the default is the left/right direction that the player is facing.

#### Player velocity reset at the end of dash

When the player's dash ends, their velocity is reset according to these rules:
1. If the dash direction was horizontal (left or right), then the reset velocity is `Player::DASH_RESET_SPEED_HORIZONTAL = 160` in that direction.
2. If the dash direction was upper left or upper right, then the reset velocity is `Player::DASH_RESET_SPEED_UP_DIAGONAL = 160` in that direction.
3. If the dash direction was up or down, then the reset velocity is `Player::DASH_RESET_SPEED_VERTICAL = 120` in that direction.
4. If the dash direction was lower left or lower right, then the velocity isn't reset at all.

#### Player silhouettes

When a player dashes, 3 silhouettes are formed at times `Player::DASH_FIRST_SNAPSHOT_TIME = 0.08`, `Player::DASH_SECOND_SNAPSHOT_TIME = 0.15` and `Player::DASH_THIRD_SNAPSHOT_TIME = 0.2` seconds respectively. These fade over time according to the formula `alpha *= std::exp(-5 * deltaTime)`. I chose exponential decay because it has the property that it is frame independent.

## Mechanics

### Dash Crystals

A dash crystal is a shiny floating object that restores the player's ability to dash when they touch it. It respawns in `DashCrystal::RESPAWN_TIME = 2.5` seconds when used.

### Touch Switches

A collection of touch switches are floating switches that are activated and turn white when touched. When all touch switches in a collection are touched, they are completely activated, and all turn pink. This is meant to activate something like a door but I haven't implemented that yet.

### Swap Blocks

Swap blocks move extremely quickly to their "final" position when the player dashes. After resting at that position for `SwapBlock::TIME_AT_END = 0.8` seconds, it starts slowly coming back to its starting position. It goes to its destination with the speed `SwapBlock::SWAP_SPEED = 720` and returns with the speed `SwapBlock::SWAP_RETURN_SPEED = 80`.

The time the swap block takes to return depends on how far its starting and final positions are. A sound is played in a loop when it is returning (and it is the only instance of a sound loop in the project right now).

### One way platforms

As simple as it sounds. You can jump through the platform from below but its solid when you stand on it.

## Misc

### Player's sprite state management

This is handled by a big if-else block. I really tried to use something better like a finite state machine but it doesn't work out very cleanly.

```
if (player.sprite_state != PlayerSpriteState::Dead && !player.isCrouching()) {
    if (player.ability_dash.isPerforming()) {
        player.sprite_state = PlayerSpriteState::Dashing;
    } else {
        if (!player.isOnGround()) {
            player.sprite_state = PlayerSpriteState::Falling;
        } else {
            if (moveSomewhere) {
                player.sprite_state = PlayerSpriteState::Running;
            } else {
                player.sprite_state = PlayerSpriteState::GroundIdle;
            }
        }
    }
}
```

### Falling

A player's y velocity is always affected by gravity: `Player::GRAVITY = 900`. The player doesn't keep accelerating while falling. Their downward y velocity is capped by `PhysicsObject::MAX_FALL = 240`.

### Crouching

A player can crouch by pressing and holding S and uncrouch by releasing it. The crouched state makes the player have a smaller hitbox. Also, there is a squeezing transformation on crouch and uncrouch that gives it a bouncy and satisfying feel.

### Player death

A player can die if they touch a kill zone. Pressing P kills the player any time. The key is only meant for debugging purposes though.

### Screen Shake

The screen shakes on important events to make the game feel responsive. It screen shakes when: a player dashes or collects a dash crystal.

### Player Squeezing

In certain situations, the player is given a squeeze-unsqueeze effect where their sprite is transformed smoothly. This is used when a player lands with velocity `PhysicsObject::MAX_FALL = 240`, or when the player jumps, or when the player crouches/uncrouches.