# tools
## game engines
[itch.io game engines used list sorted by popularity](https://itch.io/game-development/engines/most-projects), a _current_ list of game engines used by itch.io game jammers sorted by most used / popular. This is also a very good place to see source code of various simple games, before they become too large or too abstracted (often unnecessary refactoring of code); this is probably **the quickest way to _understand_ how a game is made**.

**the quickest way to make a game is: ...to make one! Making a top-down 2D game such as a schmup is the best way that I know how to learn.** Every game engine should have a top-down 2D tutorial to get you started. Use that as the base, then go from there, adding cool projectiles, player movement, etc.

(todo: for 3D? what’s the simplest?)

a quick note about the engines i listed: much of it is merely out of personal experience, personal taste, and gut feeling, yet, there are some reasons: game engines that are either written in C, or can talk (_embed_) to C (Lua), or can compile (_transpile_) down to C (Haxe, Wren?, Dart?) are chosen because they enable the engine to have the potential to be cross-platform, since most devices use C. I also favored languages that are fast, performing at near-C speeds.

a short list of video game engines, ordered by features / size, 
### 2D
  - Unity, Mono, C# or custom scripting language UnityScript preferred
  - **Godot**, Mono, custom scripting language GDScript preferred, 2d emphasis along with 3d potential
  - Heaps, Haxe/HashLink, made by the maker of the Haxe, **my personal choice** alongside Godot, examples: Dead Cells
  - Cocos2D-x, C++, huge commercial use ‘n support, even has an IDE! (Cocos Creator)
  - GameMaker, **with and without programing**—this allowed people who don’t know programming to learn in a very intuitive way and most importantly by following intrinsic passion, custom scripting language, examples: Rivals of Aether (Dan had to wait for the big GM2 update before releasing it on the Switch, and even then, it took 3 years to port), Hyper Light Drifter
  - HaxeFlixel, Haxe/native, all off the Flash programmers probably ran here
  - Construct, **no programming**, back in 2013 **this thing worked like a dream**, I have no clue how it is now...
  - **HaxePunk, Haxe/native, FlashPunk was my favorite engine but it never seemed to stay alive, though, it seems to have transcended with the users, as people made their own engines resembling FlashPunk; i think many initially ran to MonoGame, then down to building their own on top of C/C++
  - Love2D, Lua, a small engine that many people seem to... love! Sounds like a good start for Lua
  - custom game engine, **i’m guessing all of the great fighting games had engines built specifically for the game and even specifically for the target console; because of this there aren’t any good public fg specific engines [that I know of] [todo: make one!]**; it’s also unfortunate because no individual would want to write networking code
  - M.U.G.E.N.?, lol

new minimalism:  
most of these aim for minimalism, portability, independent (no dependencies)  
many use SDL, GLFW (for OpenGL and Vulkan), imGui
  - nCine, Lua
  - nimGL, Nim
  - ?, Crystal

### 3D
  - Unreal, C/C++?
  - **Unity**, this is where everyone learned 3D game programming
  - Godot
  - custom

## software frameworks
these can be used or combined to help you make your own game engine

### media frameworks, media layers, foundational frameworks, etc.
these provide access to the platform’s input (controllers) and output (graphics)  
not ordered

old classics:
  - **SDL(2), C, the de facto library**, _the_ choice, usually used as a core library, then accessed through a higher-level language
  - SFML, C++, SDL’s #1 contender?, for object-oriented thinking people, it’s just a style choice
  - LibGDX, Java, Java’s answer to SDL

the new old:
  - Sokol, C stb style, **this rides that minimal C wave but really does seem fantastic**, metal/dx3d11/etc. new stuff

high-level:
  - **MonoGame**, Mono, open-source copy of Microsoft XNA’s api, this seems like a solid foundation for those super organized systems-thinking C# people; people found this to be very similar to LibGDX
  * - FNA, Mono, an actively maintained copy of XNA 4.0 api which enables longevity... because... who knows how long a software framework will last? This is why it’s best to choose SDL or something built on top of that...
  - HashLink, Haxe, contains SDL as an optional library?, this is the foundation of Heaps.io, easy to understand for such a large engine, **probably my personal choice to start, along with oF**
  - OpenFL, Haxe, uses Lime, high-level flash-like api

creative:
- OpenFrameworks, C++, maybe uses SDL?, made for new media artists
- Cinder, C++

other:  
  - LWJGL3, Java, OpenGL, OpenAL,and OpenCL api
  - Kha, Haxe, high and low level apis, good performance but for some reason criminally unpopular
  - Lime, Haxe, uses SDL? for native targets, low-level, no renderer / only various renderer contexts are provided, a core component of OpenFL
  - NME, Haxe, uses SDL?, high-level flash-like api, unlike OpenFL this library doesn’t separate the graphics side from the i/o side
 

### graphics back-ends
these provide abstractions to access various graphics apis, some come with renderers and some don’t
  - GLFW, C?, very low-level(?) OpenGL api, the standard for OpenGL renderer
  - BGFX, C?, low level?, select a graphics api? (OpenGL, Vulkan, DirectX, etc.)
  - Diligent Engine, C++14
  - * “Diligent Engine Direct3D12, Vulkan and Metal, while supporting older platforms via Direct3D11, OpenGL and OpenGLES...uses HLSL as universal shading language on all platforms and rendering back-ends. Platform-specific shader representations (GLSL, DX bytecode or SPIRV) can be used with corresponding back-ends...

this just generates bindings of various OpenGL or Vulkan for you, to several languages:
  - GLAD

### game engine front-end
this is the part you make!

though you make this part yourself by simply adding what you need, it can help to look at other simple open-source engines to get an idea. I’d suggest looking at the following engine, ordered from simplest to most complex:
  - FlashPunk/HaxePunk, 2d, simple flash-like api combined with a 2d engine: 2d scene graph, layers, ids, entities, camera, composition (minimal inheritance, but no components)
  - Monocle Engine, 2d/3d, FlashPunk for MonoGame, added tags, turned most things into components: graphics, collision, physics, etc.
  - Luxe, 2d/3d, ecs, written really well
  - Heaps.io, 2d/3d, entity-component, with a game editor, much simpler and easier to digest than Godot, also it being written in Haxe makes it much easier to read compared to other C/C++ engines
  - Godot, 2d/3d, entity-component, with a game editor, although much smaller than Unity it’s already too complex, so you can just imagine what Unity or Unreal is like...!
  - Unity, 2d/3d, entity-component, with a game editor, although not open-source(?) it’s worth trying the most complete free-to-use engine

So, start with a media framework in your favorite language then build-up as you need from there.

### languages
personally, languages don’t bother me much. As long as it can at least do ActionScript3 did, I’m alright. Just not... objective-c. 😨 

#### game-specific
these are worth looking at for long-term game-makers, as it’s quite an investment in time. Game-specific languages probably have these features: a memory management system that’s good for game-making, ways to express game-specific things, and debugging features for game-specific problems.
- **jai**, Jonathan Blow’s baby, built alongside it’s IDE and even alongside his next game
- **beef**, built with it’s IDE to provide debug features

#### general:
try to focus on scripting languages that embed to C: “embedded scripting languages”.

newer general languages:
in general, most of these languages are just a combination of the maker’s favorite languages mixed together. None are really innovative, save rust’s memory management solution. Only only a few will catch on, become popular, have libraries, and live on.  
- **nim**, statically-typed **python syntax with perl expressiveness**, aims for efficiency, then expressiveness, then elegance, has metaprogramming too, in that order; **in my mind, this approaches quite a nice ideal** for a general programming language
- crystal, **for ruby lovers** that want to be able to embed into C
- julia, seems to be aimed at scientific purposes: data-heavy visualizations, machine learning, etc.
- wren, “Think Smalltalk in a Lua-sized package with a dash of Erlang and wrapped up in a familiar, modern syntax.”, looks like **a really cute alternative to Lua**, in case Lua is too meta-level / minimal for you and you feel safer hiding behind classes ‘n object-oriented paradigms; used ‘n heavily contributed by the maker of the Luxe engine and made by the guy who wrote the game programming patterns book / site
- odin, another cute scripting language for C, plus it parses emoticons!! 😮

current general languages:
- rust, **C++ without the problems of memory management** thanks to it’s borrow-checker solution; **memory-safe, performant, and concurrent** (for threading?); i have no clue if this is good for games or not as i’m not a low-level programmer...
- Go, well-developed, Google-supported
- D, ?
- Haskell, ?
- TypeScript, typed ecmascript, ?