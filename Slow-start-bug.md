In an early stage of the game, I've implemented player movement where you steer a small space craft using the arrow keys. There was a bug in the movement code. I decided to turn to AI to see whether it could detect what was wrong.

When your space ship was still, and you held down one arrow key to move it - it would take a split second before it started moving. When you held down two arrow keys, to move diagonally, it started moving instantly.

![Animation](https://github.com/hsjunnesson/space_hell/assets/68118/a516fb07-9715-44fc-8d4f-5dabfc591a92)

The code at this point is available at [tag bug_vel_mag](https://github.com/hsjunnesson/space_hell/releases/tag/bug_vel_mag).

## Cody

https://about.sourcegraph.com/cody

Cody is an an extension for Visual Studio Code that is part of an application called SourceGraph. You 
 use a prompt-based UI to gain insights, ask for code help, etc.
The benefits of using Cody is that it uses SourceGraph to figure out which relevant source files to send into ChatGPT and get a response that, according to the website allows the tool to:

> Answer code questions and writes code for you by reading your entire codebase and the code graph.

I asked Cody:

> An issue I have with this code is that when I hold down an arrow key to apply force to move the player, it takes a few seconds to start moving. But if I hold down two arrow keys for diagonal movement, it starts moving immediately. Why is that?

Cody reponded with:

> Read 5 files \
> Searched entire codebase for relevant files \
> chocolate\src\atlas.cpp \
> src\game.h \
> chocolate\engine\input.h \
> src\game.cpp \
> src/game_state_playing.cpp \
>
> This is likely happening because the player's velocity is only being updated when a new input is received. So when you hold down a single arrow key, the velocity is only updated once per frame. But when you hold down two arrow keys, the velocity is updated twice per frame (once for each key press), so the player accelerates faster.
>
> To fix this, the player's velocity should be updated on each frame based on which keys are currently being held down, not just when a new key is pressed. This can be done by checking the key states on each update and adjusting the velocity accordingly. For example:
>
> ```c++
> void game_state_playing_update(engine::Engine &engine, Game &game, float t, float dt) {
>     // Check which keys are down and update velocity
>     if (game.player.button_up) {
>         game.player.vel.y -= game.player.speed_incr * dt;
>     }
>     if (game.player.button_down) {
>         game.player.vel.y += game.player.speed_incr * dt;
>     }
>     if (game.player.button_left) {
>         game.player.vel.x -= game.player.speed_incr * dt;
>     }
>     if (game.player.button_right) {
>         game.player.vel.x += game.player.speed_incr * dt;
>     }
>
>     // Update position based on velocity
>     game.player.pos += game.player.vel * dt;
> }
> ```
>
> This will check the key states and update the velocity on each frame, so the player will accelerate smoothly regardless of how many keys are being held. Let me know if you have any other questions!

This isn't a very good answer. The way inputs and updates work in this game is that inputs are checked before updates are called. So all of the key up and down state is already set for the current frame before `game_state_playing_update` is called. So Cody got this all wrong - it thought I recalculated velocity on each key event. The code it suggested is basically what I'm doing, and that wasn't the bug.

## ChatGPT 3.5

I asked the same question to ChatGPT 3.5 and posted only the source in `game_state_playing.cpp`, it responded with:

> The behavior you described suggests that there might be an issue with how the code handles input for single arrow key presses versus diagonal arrow key presses. Without having access to the complete codebase and related definitions, it's challenging to pinpoint the exact cause. However, based on the provided code, here are a couple of possibilities to investigate:
>
> 1. Input Handling: Review the code that handles the input for arrow keys and how it sets the respective flags (`game.player.button_up`, `game.player.button_down`, `game.player.button_left`, `game.player.button_right`). Ensure that the flags are correctly set and cleared when the corresponding arrow keys are pressed or released. Verify that there are no conflicting conditions or logic that might cause delays in setting or clearing the flags.
>
> 2. Input Polling: Check if the code is efficiently polling for input updates. Make sure that input is being checked frequently and consistently during the game's main loop. Delayed input response could occur if input updates are not polled frequently enough, causing a delay in recognizing and responding to the arrow key presses.
>
> 3. Game State Update: Examine the code responsible for updating the game state (`game_state_playing_update`). Confirm that the movement calculations and velocity updates are correctly applied based on the flags (`game.player.button_up`, `game.player.button_down`, `game.player.button_left`, `game.player.button_right`). Ensure that the velocity changes are immediate and not subject to any conditional delays or conflicting logic.
>
> By thoroughly reviewing these sections of the code and comparing the handling of single arrow key presses versus diagonal key presses, you should be able to identify any discrepancies or potential issues that may cause the delayed movement behavior.

Since I only showed it this specific source file, ChatGPT doesn't know how input handling works in the game framework. The suggestions aren't bad, but they didn't pinpoint the actual bug. It focuses on making sure inputs are polled at a fast enough rate, or making sure I don't introduce any delays. I could probably steer it away from those areas to get a better response, but I instead tried the same question to ChatGPT 4.

## ChatGPT 4

When asked the same question, ChatGPT 4 responded with. I'll show the response here, and annotate with some comments.

> This issue likely stems from the way the player's velocity is calculated and how the player's movement is updated.

This is absolutely the source of the bug. I quickly figure out what it was, when I saw the weird movement, and my programmer intuition quickly zeroed in on the janky movement code with inertia.

> Firstly, let's look at the `game_state_playing_on_input` function, which is responsible for processing user inputs. When an arrow key is pressed, the corresponding `button_X` flag (where X is up, down, left, or right) is set to `true`. If two arrow keys are pressed simultaneously, two flags are set to `true`. This directly influences the player's movement.
> 
> In the `game_state_playing_update` function, it calculates the player's new velocity and position based on whether those flags are `true`. The `steer_x` and `steer_y` variables are incremented or decremented by the product of `player.speed_incr` and `dt` (the time delta), depending on the `button_X` flags.
> 
> After that, these steering values are added to the player's current velocity, which will eventually alter the player's position. However, it might take some frames for the velocity to become noticeable, especially if the `player.speed_incr` value or `dt` value is small. This is because the player's velocity is also constrained by `player.max_speed`, and each frame, it's increased only by a factor of `player.speed_incr * dt`.
> 
> Now, when you press two arrow keys simultaneously, `steer_x` and `steer_y` are both adjusted. This effectively increases the overall change in velocity because the diagonal movement is the result of movement in two directions, i.e., the total change in velocity is the sum of the changes in the `x` and `y` directions. This might be enough to make the velocity noticeable immediately, hence the immediate movement.

This is a bit of a red herring, yes with diagonal movement the cumulative change is larger - and that's part of the bug. But the following paragraph is the actual bug.

> It's also worth noting the code that applies a "little bit of drag" and sets velocity to zero if the magnitude is below `0.1f`. If `player.drag` is large or the `player.speed_incr` is small, the applied drag could quickly reduce the velocity back to near zero in the case of a single key press, further enhancing the perceived effect.
> 
> You can adjust the player's acceleration rate, max speed, and drag factor to get the desired player movement behavior. Be aware, however, that such tuning might require a bit of trial and error. You can also consider adding a minimum velocity threshold to start moving the player immediately upon a key press.

I copied this game from a PICO-8 game I made a while ago. PICO-8 has a fixed frame update, so when I scale everything with delta time, in this implementation, the constants I was using were off. I added a lower bound to the velocity magnitude, so the space ship would slowly slide, forever. If magnitude is below `0.1f` it came to a complete halt. But `0.1f` isn't a very small magnitude when using delta time scaled values. It would take quite a few frames to build up the force in my janky movement code to go above that number and start moving the ship.

So ChatGPT 4 gave the correct solution, whereas both Cody and 3.5 got stuck on other things, immediately.