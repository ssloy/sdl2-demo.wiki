# Step 1: open a window

<img src="https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/1.png" width="640"/>

```cpp
#include <iostream>
#include <SDL.h>

int main() {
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

    while (1) { // main game loop
        SDL_Event event; // handle window closing
        if (SDL_PollEvent(&event) && (SDL_QUIT==event.type || (SDL_KEYDOWN==event.type && SDLK_ESCAPE==event.key.keysym.sym)))
            break; // quit
        SDL_RenderClear(renderer); // re-draw the window
        SDL_RenderPresent(renderer);
    }

    SDL_DestroyRenderer(renderer);
    SDL_DestroyWindow(window);
    SDL_Quit();
    return 0;
}
```

# Step 2: FPS counter
![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/resources/numbers.png)


`sprite.h`

```cpp
struct Sprite {
    Sprite(SDL_Renderer *renderer, const std::string filename, const int width) : width(width) {
        SDL_Surface *surface = SDL_LoadBMP(filename.c_str());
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

    SDL_Rect rect(const int idx) const { // choose the right texture
        return { idx*width, 0, width, height };
    }

    ~Sprite() {
        if (texture) SDL_DestroyTexture(texture);
    }

    SDL_Texture *texture = nullptr; // well duh
    int width   = 0; // single sprite width (texture width = width * nframes)
    int height  = 0; // sprite height
    int nframes = 0; // number of frames in the animation sequence
};
```

`fps_counter.h`
```cpp
using Clock = std::chrono::high_resolution_clock;
using TimeStamp = std::chrono::time_point<Clock>;

#include "sprite.h"

struct FPS_Counter {
    FPS_Counter(SDL_Renderer *renderer) :
        numbers(renderer, std::string(RESOURCES_DIR) + "numbers.bmp", 24),
        renderer(renderer) {
    }

    void draw() {
        cnt1++;
        double dt = std::chrono::duration<double>(Clock::now() - timestamp).count();
        if (dt>=.3) { // every 300 ms update current FPS reading
            cnt2 = cnt1/dt;
            cnt1 = 0;
            timestamp  = Clock::now();
        }
        std::string str = std::to_string(cnt2); // extract individual digits
        SDL_Rect dst = {4, 16, numbers.width, numbers.height};
        for (const char c : str) { // iterate through the digits
            SDL_Rect src = numbers.rect(c-'0');
            SDL_RenderCopy(renderer, numbers.texture, &src, &dst); // draw current digit
            dst.x += numbers.width + 4;
        }
    }

    int cnt1 = 0, cnt2 = 0;
    Sprite numbers;
    SDL_Renderer *renderer;   // draw here
    TimeStamp timestamp = Clock::now();
};
```
`fps_counter.draw();` inside main loop `while(1) { ... }`.


![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/2.gif)

# Step 3: calm down with the FPS

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/3.gif)

# Step 4: draw the environment

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/resources/ground.png)

<img src="https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/4.png" width="640"/>

# Step 5: character animation
![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/resources/walk.png)

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/5.gif)

# Step 6: keyboard handling and collision detection

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/6.gif)

# Step 7: add gravity!

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/7.gif)

# Final touches

![](https://raw.githubusercontent.com/ssloy/sdl2-demo/main/doc/capture.gif)



