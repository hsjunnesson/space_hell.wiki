I added `/Wall /WX` to my compile settings to force me to fix a lot of warnings. I wanted to test how the tools could help me with build errors.

I got this warning:

```
[build] C:\Users\Hans\Documents\GitHub\space_hell\src\game.h(61,11): error C2220: the following warning is treated as an error [C:\Users\Hans\Documents\GitHub\space_hell\build\space_hell.vcxproj]
[build] C:\Users\Hans\Documents\GitHub\space_hell\src\game.h(61,11): warning C4820: 'game::Player': '3' bytes padding added after data member 'game::Player::button_action' 
```

The relevant part of `game.h` here is this struct:

```c++
struct Player {
    int32_t score = 0;
    math::Vector2f pos = {0.0f, 0.0f};
    math::Vector2f vel = {0.0f, 0.0f};
    bool button_up = false;
    bool button_down = false;
    bool button_left = false;
    bool button_right = false;
    bool button_action = false;
    float speed_incr = 4.0f;
    float max_speed = 20.0f;
    float drag = 0.025f;
    math::Rect bounds = {0,4, 8,6};
};
```

It's clear to see that this struct isn't fully aligned:

![image](https://github.com/hsjunnesson/space_hell/assets/68118/a1b5e4fe-31e5-4814-81c4-d8222900a82a)

## Cody

One of the neat things with Cody is that the extension enables you to click in the gutter of almost any buffer and pop up an input prompt to Cody.
I was able to click directly on the offending line in the build output window and ask "How do I fix this error?" and Cody answered correctly:

> To fix this warning, you need to add padding to the game::Player struct to align the next member on a 4 byte boundary.
>
> You can do this by adding a char padding member:
>
> ``` c++
> struct Player {
>     // ...
>     char button_action;
>     char padding[3]; // Add 3 byte padding
>     // ...
> };
> ```
>
> The warning is occurring because the next member after button_action is not aligned on a 4 byte boundary for the platform (likely x86/x64). By adding the padding, you ensure the next member will be properly aligned.

I followed up with "Can I rearrange the members of the Player struct to be aligned, without padding?" to which Cody answered:

> Yes, you can rearrange the members of the Player struct to be aligned without padding in C++ by grouping members of the same type together:
>
> ``` c++
> struct Player {
>     int32_t score = 0;
>     
>     float speed_incr = 4.0f; 
>     float max_speed = 20.0f;
>     float drag = 0.025f;
>     
>     math::Vector2f pos = {0.0f, 0.0f};
>     math::Vector2f vel = {0.0f, 0.0f};
>     
>     bool button_up = false;
>     bool button_down = false; 
>     bool button_left = false;
>     bool button_right = false;
>     bool button_action = false;
>     
>     math::Rect bounds = {0,4, 8,6};
> };
> ```
>
> This will group:
>
> The int32_t score \
> The 3 float members \
> The 2 math::Vector2f members \
> The 5 bool members \
> The math::Rect bounds \
> Together without any padding between them.

This, however, is wrong. There's no way to Tetris puzzle these members so they neatly align.

I followed up with "This does not work - I have five bools, and all the other members align on 4 bytes, so there's no way this will align. Can you suggest a rewrite that uses other members?" and Cody answered:

> You're right, my previous suggestion will not work since the 5 bool members will not align with the 4 byte members. A better approach would be to use bitfields for the bools:
>
> ``` c++
> struct Player {
>     int32_t score = 0;
>     
>     float speed_incr = 4.0f; 
>     float max_speed = 20.0f;
>     float drag = 0.025f;
>     
>     math::Vector2f pos = {0.0f, 0.0f};
>     math::Vector2f vel = {0.0f, 0.0f};
>     
>     uint32_t buttons : 5; // Use 5 bit bitfield for the buttons
>     
>     math::Rect bounds = {0,4, 8,6};
> }; 
> ```
>
> The uint32_t buttons : 5; bitfield will pack the 5 bools into 5 bits, aligning the struct. You can access the bitfield like:
>
> ``` c++
> player.buttons = 0b00101; // Set buttons to 0b00101 
> if (player.buttons & 0b00001) { // Check if first button is set
>     // ...
> }
> ```
>
> This is a common technique to pack bools into a struct while keeping it aligned. Let me know if you have any other questions!

A decent suggestion at least.

## ChatGPT 3.5

I asked ChatGPT the same thing:

> How do I fix this error?

> [build] C:\Users\Hans\Documents\GitHub\space_hell\src\game.h(61,11): error C2220: the following warning is treated as an error [C:\Users\Hans\Documents\GitHub\space_hell\build\space_hell.vcxproj]
> [build] C:\Users\Hans\Documents\GitHub\space_hell\src\game.h(61,11): warning C4820: 'game::Player': '3' bytes padding added after data member 'game::Player::button_action' 

> This is game.h:
> ...

It responded with:

> The error you're encountering is a warning treated as an error. The warning indicates that padding bytes have been added after the `button_action` member of the `game::Player` struct in the `game.h` file. Padding bytes are added by the compiler for memory alignment purposes, but they can sometimes indicate suboptimal memory usage.
>
> To fix this error, you have a few options:
>
> 1. Disable treating this warning as an error:
>    - Locate the build settings in your project configuration.
>    - Look for a flag or option related to treating warnings as errors.
>    - Disable the option to treat warnings as errors.
>    - Recompile your project.
>
> 2. Rearrange the members of the `game::Player` struct:
>    - Reorder the members of the `game::Player` struct to eliminate the padding issue.
>    - Place the `button_action` member before the `bool` members (`button_up`, `button_down`, etc.).
>    - Recompile your project.
>
>    ```cpp
>    struct Player {
>        int32_t score = 0;
>        math::Vector2f pos = {0.0f, 0.0f};
>        math::Vector2f vel = {0.0f, 0.0f};
>        bool button_action = false;  // Move this member before the bool members
>        bool button_up = false;
>        bool button_down = false;
>        bool button_left = false;
>        bool button_right = false;
>        float speed_incr = 4.0f;
>        float max_speed = 20.0f;
>        float drag = 0.025f;
>        math::Rect bounds = {0,4, 8,6};
>    };
>    ```
>
> 3. Use compiler-specific directives to control structure padding:
>    - Consult your compiler's documentation for compiler-specific directives that control structure padding.
>    - You may find directives like `#pragma pack` or compiler-specific attributes that control structure alignment.
>    - Apply the appropriate directive or attribute to adjust the padding behavior.
>    - Recompile your project.
>
> Remember to backup your code before making any changes, and consider the implications of altering the memory layout of the `Player` struct on other parts of your code that rely on it.

This response is mostly nonsense. It first suggest I turn off "treat warnings as errors", then it suggests rearranging members. Which won't work.

## ChatGPT 4

I tried the same prompt and this was the response from ChatGPT 4:

> The warning C4820 is triggered because of structure padding. In C++, types require memory alignment. This means that the memory address at which a type starts must be a multiple of the size of that type. 
>
> In your `Player` struct, you have several `bool` data members. A `bool` typically takes 1 byte of memory, but modern machines usually deal with memory in 2-byte (or more, often 4-byte or 8-byte) chunks. 
>
> The compiler will "pad" your struct by adding extra bytes after your `bool` variables to ensure the data after it will be correctly aligned in memory. This is where the "3 bytes padding added after data member 'game::Player::button_action'" message comes from.
>
> One potential way to remove this warning, is to rearrange your struct so that variables of the same size are grouped together. Here's an example:
>
> ```cpp
> struct Player {
>     int32_t score = 0;
>     float speed_incr = 4.0f;
>     float max_speed = 20.0f;
>     float drag = 0.025f;
>     math::Vector2f pos = {0.0f, 0.0f};
>     math::Vector2f vel = {0.0f, 0.0f};
>     math::Rect bounds = {0,4, 8,6};
>     bool button_up = false;
>     bool button_down = false;
>     bool button_left = false;
>     bool button_right = false;
>     bool button_action = false;
> };
> ```
>
> However, rearranging a struct can cause unexpected results in certain cases, especially if you are relying on the current order somewhere else in your code. If this isn't an issue and you're confident it won't introduce other bugs, you can proceed with this change.
>
> Another way to solve this issue, is to disable the warning using `#pragma warning(disable: 4820)`. Please note that this would suppress the warning about the padding and would not actually remove the padding. But be aware that, generally, it's not a good idea to disable warnings without fully understanding their implications.

Surprisingly, version 4 didn't give me a good solution either. Just suggested rearranging members - which won't work, and turning off warnings.

A win for Cody this time.