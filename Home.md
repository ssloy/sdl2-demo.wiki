This text is intended for those who are just started programming. I teach initiation to C/C++ at my local university, and as a practicum I offer to program any game (I can't stand projects like "software for booking CDs in the local library"). Accordingly, to help beginners, I made some blanks from which you can start your project. To give an example, [here is](https://github.com/ssloy/tinyraycaster/wiki) the blank of an old-school FPS in 486 lines of C++ , and [here](https://www.youtube.com/watch?v=Ekomnk1eNFU) you can see what freshmen made of it.

This time it will be even simpler, I want to make a blank for a simple platformer game, this is what the result looks like:
![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/capture.gif)

At the moment of this writing, [the repo](https://github.com/ssloy/sdl2-demo) contains less than 300 loc:
```sh
ssloy@khronos:~/sdl2-demo/src$ cat *.cpp *.h | wc -l
296
```

My experience shows that just laying out the code is not enough. It is necessary to describe in detail how I arrived at this code, because the most important skill of a programmer is to be able to break down a complex problem into a number of simpler subtasks, each of which is easily solved.

So, let's go!

# Step 1: Compile the project and open the window
I know nothing about GUI libraries, so I chose the first one I could find, the SDL. The first step is the most difficult. You need to be able to compile an empty project, and link to the selected library. The first task is to open an empty window, and handle the event of closing it. [Here](https://github.com/ssloy/sdl2-demo/tree/b2c45dd6fa1dae0b2f17406cde0dd5be436d9d6d) you can find the corresponding commit:

<img src="https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/1.png" width="640"/>

Initially I wanted to make a draft repository, and then clean up the history, remove stupid bugs, make a nice "one commit per feature", but then a thing happened: as soon as I created the repository, it was immediately forked by a couple of people, one of whom also sent me a pull request 😳. Accordingly, I can no longer purge the story without breaking their repos. This is the cost of the fame (I have 2.4k followers on the github 🤓). Therefore, I lay the repo as it is.

The CMakeLists.txt assembly file is better taken from [the latest version](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/CMakeLists.txt), it links to SDL2 if it finds it in the system, otherwise it pulls up the sources, and compiles it itself. 

To open an empty window, this is what the code looks like:
```cpp
#include <iostream>
#define SDL_MAIN_HANDLED
#include <SDL.h>

void main_loop(SDL_Renderer *renderer) {
    while (1) { // main game loop
        SDL_Event event; // handle window closing
        if (SDL_PollEvent(&event) && (SDL_QUIT==event.type || (SDL_KEYDOWN==event.type && SDLK_ESCAPE==event.key.keysym.sym)))
            break; // quit
        SDL_RenderClear(renderer); // re-draw the window
        SDL_RenderPresent(renderer);
    }
}

int main() {
    SDL_SetMainReady(); // tell SDL that we handle main() function ourselves, comes with the SDL_MAIN_HANDLED macro
    if (SDL_Init(SDL_INIT_VIDEO)) {
        std::cerr << "Failed to initialize SDL: " << SDL_GetError() << std::endl;
        return -1;
    }

    SDL_Window   *window   = nullptr;
    SDL_Renderer *renderer = nullptr;
    if (SDL_CreateWindowAndRenderer(1024, 768, SDL_WINDOW_SHOWN | SDL_WINDOW_INPUT_FOCUS, &window, &renderer)) {
        std::cerr << "Failed to create window and renderer: " << SDL_GetError() << std::endl;
        return -1;
    }
    SDL_SetWindowTitle(window, "SDL2 game blank");
    SDL_SetRenderDrawColor(renderer, 210, 255, 179, 255);

    main_loop(renderer); // all interesting things happen here

    SDL_DestroyRenderer(renderer);
    SDL_DestroyWindow(window);
    SDL_Quit();
    return 0;
}
```
Actually, there's nothing supernatural there: we initialize the SDL, create a window with the rendering area and run the main game loop. At the event of closing the window or pressing escape we exit the loop and clear the memory. Piece of cake.

# Step 2: fps counter
In the second step I decided to display the number of screen refreshes per second, I want to see a result like this (don't be scared by 40k fps, we're not doing a thing in the main loop after all!)
![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/2.gif)

For this we need two things:
* learn how to count the number of screen redraws per second
* learn how to display it on the screen

Let's start by rendering the counter. At first I wanted to render the text with aid of SDL_ttf library, but then I found out that it pulls other dependencies and I got lazy to make build scripts if they aren't already installed. So I decided to do something much dumber: I drew ten digits of size 24x30 pixels, and packed them into one .bmp file of size 240x30 pixels:

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/resources/numbers.png)

In any case I need to be able to work with sprites, so why not use the same technique to draw the counter? So here's the struct for handling sprites:
```cpp
struct Sprite {
    Sprite(SDL_Renderer *renderer, const std::string filename, const int width) : width(width) {
        SDL_Surface *surface = SDL_LoadBMP((std::string(RESOURCES_DIR) + filename).c_str());
        if (!surface) {
            std::cerr << "Error in SDL_LoadBMP: " << SDL_GetError() << std::endl;
            return;
        }
        if (!(surface->w%width) && surface->w/width) { // image width must be a multiple of sprite width
            height  = surface->h;
            nframes = surface->w/width;
            texture = SDL_CreateTextureFromSurface(renderer, surface);
        } else
            std::cerr << "Incorrect sprite size" << std::endl;
        SDL_FreeSurface(surface);
    }

    SDL_Rect rect(const int idx) const { // choose the sprite number idx from the texture
        return { idx*width, 0, width, height };
    }

    ~Sprite() { // do not forget to free the memory!
        if (texture) SDL_DestroyTexture(texture);
    }

    SDL_Texture *texture = nullptr; // the image is to be stored here
    int width   = 0; // single sprite width (texture width = width * nframes)
    int height  = 0; // sprite height
    int nframes = 0; // number of frames in the animation sequence
};
```
In the object state variables we have a pointer to the texture itself, the width of one sprite, the height of the sprite, and the number of sprites in the texture. The constructor simply loads the .bmp file and checks that its dimensions are as expected. And the method `rect(idx)` allows you to select a sprite with the index `idx` for its subsequent rendering in the rendering area.

Now let's talk about the counter. I created a struct called `FPS_Counter`, and I simply call its method `.draw()` inside the main loop:
```cpp
void main_loop(SDL_Renderer *renderer) {
    FPS_Counter fps_counter(renderer);
    while (1) { // main game loop
        [...]
        SDL_RenderClear(renderer); // re-draw the window
        fps_counter.draw();
        SDL_RenderPresent(renderer);
    }
}
```
The `.draw()` method counts the calls, and draws (well duh) the counter using the sprites with digits. Let's take a closer look at this struct. The basic idea is to measure the number of calls to `.draw()` from time to time, say every 300ms. Accordingly, I have two ints - `fps_prev` stores the last measured fps value, and `fps_cur` is the current counter. I also need to store a `timestamp` to keep track of those 300ms. This is what the full code of the structure looks like:

```cpp
struct FPS_Counter {
    FPS_Counter(SDL_Renderer *renderer) : renderer(renderer), numbers(renderer, "numbers.bmp", 24) {}

    void draw() {
        fps_cur++;
        double dt = std::chrono::duration<double>(Clock::now() - timestamp).count();
        if (dt>=.3) { // every 300 ms update current FPS reading
            fps_prev = fps_cur/dt;
            fps_cur = 0;
            timestamp = Clock::now();
        }
        SDL_Rect dst = {4, 16, numbers.width, numbers.height}; // first character will be drawn here
        for (const char c : std::to_string(fps_prev)) { // extract individual digits of fps_prev
            SDL_Rect src = numbers.rect(c-'0'); // crude conversion of numeric characters to int: '7'-'0'=7
            SDL_RenderCopy(renderer, numbers.texture, &src, &dst); // draw current digit
            dst.x += numbers.width + 4; // draw characters left-to-right, +4 for letter spacing (TODO: add padding directly to the .bmp file)
        }
    }

    int fps_cur  = 0; // the FPS readings are updated once in a while; fps_cur is the number of draw() calls since the last reading
    int fps_prev = 0; // and here is the last fps reading
    TimeStamp timestamp = Clock::now(); // last time fps_prev was updated
    SDL_Renderer *renderer; // draw here
    const Sprite numbers;   // "font" file
};
```
`fps_counter.draw();` inside main loop `while(1) { ... }`.

[Here](https://github.com/ssloy/sdl2-demo/commit/46479b98dbd27f20c33c4fbd23802ce581a7c67b) you can see a commit with working code.

# Step 3: Let us calm down with the FPS
At this point, my laptop's fans are spinning so hard that it's trying to fly away. Let's reduce the load on the CPU. Let us reduce the number of main loop iterations to 50 times per second. The most naive option is something like this code:
```cpp
    while (1) { // main game loop
        do_something();
        sleep(20);
    }
}
```
We can simply insert a 20 millisecond delay into the body of the loop, thus limiting the FPS to 50 max. However, here we assume that the running time of `do_nothing()` is negligible. And what if it suddenly executes, say, in 12ms? Then we need a delay of 8, not 20, otherwise the FSP drops drastically. And it also depends on the computer... So I propose the following approach:
```cpp
    TimeStamp timestamp = Clock::now();
    while (1) { // main game loop
        double dt = std::chrono::duration<double>(Clock::now() - timestamp).count();
        if (dt<.02) { // 50 FPS regulation
            std::this_thread::sleep_for(std::chrono::milliseconds(1));
            continue;
        }
        timestamp = Clock::now();
        do_something();
    }
}
```
We simply store a `timestamp` corresponding to the last screen rendering, and forbid to iterate the loop until 20 milliseconds have elapsed. The 1ms delay is inserted so as not to load the CPU 100% with empty time checks. Of course, in a real game this time would be better spent to do something useful like compute physics.

So, here is the result:

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/3.gif)

# Step 4: draw the level
Now let's draw the level, [here](https://github.com/ssloy/sdl2-demo/commit/5813d7d3e971b4e280419f50830b47b1187e25c0) the corresponding commit. I want to see a result like this:
<img src="https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/4.png" width="640"/>

To do this, I first drew a 768 x 128 texture, in which I have packed six 128x128 cobbles sprites:

<img src="https://raw.githubusercontent.com/ssloy/sdl2-demo/main/resources/ground.png " width="640"/>

My screen is divided into 192 cells (16 horizontally and 12 vertically), and each cell corresponds to some texture. 

I created a `Map` structure, which is used as follows in the main loop:
```cpp
    Map map(renderer);
    while (1) { // main game loop
        [...]
        SDL_RenderClear(renderer); // re-draw the window
        map.draw();
        SDL_RenderPresent(renderer);
    }
```

The struct is defined as follows:
```cpp
struct Map {
    Map(SDL_Renderer *renderer) : renderer(renderer), textures(renderer, "ground.bmp", 128) {
        assert(sizeof(level) == w*h+1); // +1 for the null terminated string
        int window_w, window_h;
        if (!SDL_GetRendererOutputSize(renderer, &window_w, &window_h)) {
            tile_w = window_w/w;
            tile_h = window_h/h;
        } else
            std::cerr << "Failed to get renderer size: " << SDL_GetError() << std::endl;
    }

    void draw() { // draw the level in the renderer window
        for (int j=0; j<h; j++)
            for (int i=0; i<w; i++) {
                if (is_empty(i, j)) continue;
                SDL_Rect dst = { tile_w*i, tile_h*j, tile_w, tile_h };
                SDL_Rect src = textures.rect(get(i,j));
                SDL_RenderCopy(renderer, textures.texture, &src, &dst);
            }
    }

    int get(const int i, const int j) const { // retreive the cell, transform character to texture index
        assert(i>=0 && j>=0 && i<w && j<h);
        return level[i+j*w] - '0';
    }

    bool is_empty(const int i, const int j) const {
        assert(i>=0 && j>=0 && i<w && j<h);
        return level[i+j*w] == ' ';
    }

    SDL_Renderer *renderer; // draw here
    int tile_w = 0, tile_h = 0; // tile size in the renderer window

    const Sprite textures;         // textures to be drawn
    static constexpr int w = 16; // overall map dimensions, the array level[] has the length w*h+1 (+1 for the null character)
    static constexpr int h = 12; // space character for empty tiles, digits indicate the texture index to be used per tile
    static constexpr char level[w*h+1] = " 123451234012340"\
                                         "5              5"\
                                         "0              0"\
                                         "5          5   5"\
                                         "0          0   0"\
                                         "512340   12345 5"\
                                         "0              0"\
                                         "5             51"\
                                         "0     50      12"\
                                         "5          51234"\
                                         "0          12345"\
                                         "1234012345052500";
};
```
The most important thing here is the `level` array, that determines which cell corresponds to which texture. In the `.draw()` method, I iterate over all cells, and for each unoccupied one, I draw the corresponding sprite. The auxiliary methods `is_empty(i, j)` and `get(i, j)` let me determine if a cell indiced by `i, j` is empty, and retrieve the sprite number. In the constructor, I just load the corresponding .bmp file and determine the size of the cell in screen pixels.

# Step 5: the character and his animation
There's not much left: the character himself. First, let's learn how to show animations. I took a pencil and drew a sequence of frames that shows a walking character:

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/resources/walk.png)

I want to get a result like this (commit to [here](https://github.com/ssloy/sdl2-demo/commit/5067bbee5df83bd4fd08afeab029d0fe84f6627a)):

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/5.gif)

Don't insult me for crooked drawings, I'm a programmer, not an artist! So how do we show them on the screen? First, let's describe the struct that will be responsible for the animations:
```cpp
struct Animation : public Sprite {
    Animation(SDL_Renderer *renderer, const std::string filename, const int width, const double duration, const bool repeat) :
        Sprite(renderer, filename, width), duration(duration), repeat(repeat) {}

    bool animation_ended(const TimeStamp timestamp) const { // is the animation sequence still playing?
        double elapsed = std::chrono::duration<double>(Clock::now() - timestamp).count(); // seconds from timestamp to now
        return !repeat && elapsed >= duration;
    }

    int frame(const TimeStamp timestamp) const { // compute the frame number at current time for the the animation started at timestamp
        double elapsed = std::chrono::duration<double>(Clock::now() - timestamp).count(); // seconds from timestamp to now
        int idx = static_cast<int>(nframes*elapsed/duration);
        return repeat ? idx % nframes : std::min(idx, nframes-1);
    }

    SDL_Rect rect(const TimeStamp timestamp) const { // choose the right frame from the texture
        return { frame(timestamp)*width, 0, width, height };
    }

    const double duration = 1; // duration of the animation sequence in seconds
    const bool repeat = false; // should we repeat the animation?
};
```
The animation struct is not much different from simple sprites, so I inherited it from the `Sprite` structure. It has two extra members: animation play time and a boolean value that tells if you want to play the animation in a loop. The constructor is simply inherited from the `Sprite` constructor, and the additional methods let you know if the playback is over (`animation_ended(timestamp)`), and get the current frame of the animation (`frame(timestamp)` + `rect(timestamp)`).

Now it remains to describe the character:
```cpp
struct Player {
    enum States {
        REST=0, TAKEOFF=1, FLIGHT=2, LANDING=3, WALK=4, FALL=5
    };

    Player(SDL_Renderer *renderer) :
        renderer(renderer),
        sprites{Animation(renderer, "rest.bmp",    256, 1.0, true ),
                Animation(renderer, "takeoff.bmp", 256, 0.3, false),
                Animation(renderer, "flight.bmp",  256, 1.3, false),
                Animation(renderer, "landing.bmp", 256, 0.3, false),
                Animation(renderer, "walk.bmp",    256, 1.0, true ),
                Animation(renderer, "fall.bmp",    256, 1.0, true )} {
    }

    void draw() {
        SDL_Rect src = sprites[state].rect(timestamp);
        SDL_Rect dest = { int(x)-sprite_w/2, int(y)-sprite_h, sprite_w, sprite_h };
        SDL_RenderCopyEx(renderer, sprites[state].texture, &src, &dest, 0, nullptr, backwards ? SDL_FLIP_HORIZONTAL : SDL_FLIP_NONE);
    }

    double x = 150, y = 200; // coordinates of the player
    bool backwards = false;  // left or right

    int state = WALK;
    TimeStamp timestamp = Clock::now();

    const int sprite_w = 256; // size of the sprite on the screen
    const int sprite_h = 128;

    SDL_Renderer *renderer;   // draw here
    std::array<Animation,6> sprites; // sprite sequences to be drawn
};
```

I have prepare a terrain for the fact that the character will have several distinctive states (walking, jumping, falling). I set the player's position on the screen with the variables `x` and `y`, they correspond to the balls of the feet. The left/right direction is given by the boolean value `backwards`, and the variable `timestamp` tracks the animation has started playing.

Usage of this structure is identical to using the map and fps counter:
```cpp
    Player player(renderer);
    while (1) { // main game loop
        [...]
        SDL_RenderClear(renderer); // re-draw the window
        [...]
        player.draw();
        SDL_RenderPresent(renderer);
    }
```

# Step 6: keyboard polling and collision handling
Now let's learn how to poll the keyboard and handle collisions with the map ([here's the commit](https://github.com/ssloy/sdl2-demo/commit/dcce2dff5b8435d18ae85c07b0ee50f3a1c058d9)). I want to get a result like this:

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/6.gif)

To handle the keyboard, I added a function `handle_keyboard()` which calls `set_state()` depending on which cursor arrows are pressed:
```cpp
    void handle_keyboard() {
        const Uint8 *kbstate = SDL_GetKeyboardState(NULL);
        if (state==WALK && !kbstate[SDL_SCANCODE_RIGHT] && !kbstate[SDL_SCANCODE_LEFT])
            set_state(REST);
        if (state==REST && (kbstate[SDL_SCANCODE_LEFT] || kbstate[SDL_SCANCODE_RIGHT])) {
            backwards = kbstate[SDL_SCANCODE_LEFT];
            set_state(WALK);
        }
    }

    void set_state(int s) {
        timestamp = Clock::now();
        state = s;
        if (state==REST)
            vx = 0;
        if (state==WALK)
            vx = backwards ? -150 : 150;
    }
```

To change the position on the screen I call the function `update_state`, which does this by changing the state variable `x`:
```cpp
    void update_state(const double dt, const Map &map) {
        x += dt*vx; // candidate coordinates prior to collision detection
        if (!map.is_empty(x/map.tile_w, y/map.tile_h)) { // horizontal collision detection
            int snap = std::round(x/map.tile_w)*map.tile_w; // snap the coorinate to the boundary of last free tile
            x = snap + (snap>x ? 1 : -1);              // be careful to snap to the left or to the right side of the free tile
            vx = 0; // stop
        }
    }
```
First of all, I update the coordinate: `x += dt*vx`, and then I check if this coordinate falls into a non-empty cell of the map. If it does, I stop the character, and update the `x` so that it's on the edge of the non-empty cell.

# Step 7: gravity!
Gravity is really easy to add, the behavior for y coordinate is identical to the behavior of x with one exception: we need to update the vertical speed `vy += dt*300`, where 300 is the free fall acceleration of 300 pixels per second per second.
```cpp
    void update_state(const double dt, const Map &map) {
        [...]
        y  += dt*vy;  // prior to collision detection
        vy += dt*300;   // gravity
        [...]
    }
```
I won't even describe the vertical collision handling, it's no different from the horizontal one, [take the commit here](https://github.com/ssloy/sdl2-demo/commit/fad74977cdc12ad09f6f7ed3f7d846efe564d666), and here's the result:

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/7.gif)

# Final touches

The only thing left to add to our masterpiece is jump handling. This is done by setting the initial speeds `vx` and `vy` depending on the combination of cursor keys. Just for fun, I have high jumps and long jumps:

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/capture.gif)

# Conclusion
Well, that's pretty much it. As promised, I have delivered a playable demo under 300 lines of code.

My goal was to explain the basics of the primitive platformer, and I am very curious to see what my students will come up with this year. 

Do not forget to check out [wiki pages of my tiny* repositories](https://github.com/ssloy).
Have fun!
