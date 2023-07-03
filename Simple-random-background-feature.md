I wanted to try out using the tools to create a simple feature, while most of the base structure of the game is in place.
The commit where I did this can be found at [tag simple_feature](https://github.com/hsjunnesson/space_hell/releases/tag/simple_feature)

![image](https://github.com/hsjunnesson/space_hell/assets/68118/4d2fa4dd-c2de-49e8-8356-3b3c77476cdf)

The game is in a playable state - you can zip around in the space ship, picking up food and dodging bullets.

The original PICO-8 game I made has a background where I hand-placed a few star sprites, and I wanted to replicate this look.

![image](https://github.com/hsjunnesson/space_hell/assets/68118/426a3ea7-3c70-420a-abae-523ee12a4403)

I asked Cody this:

>I want to add a feature that will randomly add 10 background sprites to my game. I want these background sprites to just be cosmetic, not affect players, enemies, bullets, food, etc. They should be created in game_state_playing_enter, and I want their position to be static.

They responded with

> Here is the code to add 10 random background sprites in game_state_playing_enter:
>
> ``` c++
> void game_state_playing_enter(engine::Engine &engine, Game &game) {
>     // Existing code...
>
>     // Add 10 random background sprites
>     for (int i = 0; i < 10; ++i) {
>         Sprite background;
>         background.sprite = rnd_pcg_range(&random_device, 863, 879); // Random sprite from 863 to 879
>         background.pos.x = rnd_pcg_range(&random_device, 0, game.canvas->width - background.bounds.size.x);
>         background.pos.y = rnd_pcg_range(&random_device, 0, game.canvas->height - background.bounds.size.y);
>         array::push_back(game.background_sprites, background);
>     }
> }
> ```
>
> This will:
>
>- Pick a random sprite between 863 to 879 for the background
>- Pick a random x position between 0 and the canvas width minus the sprite width
>- Pick a random y position between 0 and the canvas height minus the sprite height
>- Add the background sprite to an array called game.background_sprites
>
> Then you'll want to render these background sprites in game_state_playing_render:
>
> ``` c++
> void game_state_playing_render(engine::Engine &engine, Game &game) {
>     // Existing code...
>     
>     // Render background sprites
>     for (Sprite *sprite = array::begin(game.background_sprites); sprite != array::end(game.background_sprites); ++sprite) {
>         sprite(c, sprite->sprite, (int32_t)sprite->pos.x, (int32_t)sprite->pos.y);
>     }
> }
> ```
>
> This will simply render all the background sprites in the array. Let me know if you have any other questions!

This is a pretty good response. It doesn't show how the `Sprite` struct looks, but it's simple to infer from the usage. It clearly sees and mimics the way I use [rnd.h](https://github.com/mattiasgustavsson/libs/blob/main/rnd.h) which is a third-party library that's used elsewhere in this file. It also correctly uses the c-style API from [bitsquid-foundation](https://github.com/hsjunnesson/bitsquid-foundation), but that's also because it's seen it in use - it didn't parse the API, or otherwise read the headers for these libraries. Cody makes a little report which files it reads to give you the prompt, and for this one it says:

> Read 4 files \
> Searched entire codebase for relevant files \
> chocolate\engine\sprites.h \
> chocolate\engine\engine.h \
> src\game_state_playing.cpp \
> src/game_state_playing.cpp

The only thing that's a bug, or a semantic issue is in this suggestion:

``` c++
for (Sprite *sprite = array::begin(game.background_sprites); sprite != array::end(game.background_sprites); ++sprite) {
    sprite(c, sprite->sprite, (int32_t)sprite->pos.x, (int32_t)sprite->pos.y);
}
```

It loops through the `background_sprites`, but the initialization expression assigns the sprite to `sprite` which then shadows the function `sprite()`, which gives me the error "term does not evaluate to a function taking 4 arguments."

But when I asked Cody about it: "What does this error mean?", using the context relevant prompt, it didn't really give me a good response:

> That line of code is attempting to draw a sprite at the position (sprite->pos.x, sprite->pos.y). However, sprite() is undefined, so that line will cause a compiler error.
>
> Some possibilities:
>
> 1. sprite() is a function that needs to be defined. It likely draws a sprite to the screen.
> 2. sprite is meant to be sprite.draw() or some other member function of the sprite object.
> 3. There is a missing #include for the header file that contains the sprite() definition.
> 4. sprite() comes from an external library and the appropriate library needs to be linked.
>
> Without more context about the codebase and tools being used, it's hard to determine the exact cause and solution for this error. But it looks like that line is just missing a definition or declaration for the sprite() function it's trying to call.

None of these responses are correct. I tried asking again, and got new, incorrect responses:

> This error means that there is a function call with 4 arguments, but the term/identifier used does not refer to a function that takes 4 arguments. So there is likely a mismatch in the number of arguments being passed to a function.

But, after fixing this bug, it all works well enough.

![image](https://github.com/hsjunnesson/space_hell/assets/68118/7e0c5b6c-8e91-4260-916c-50e05597a10d)
