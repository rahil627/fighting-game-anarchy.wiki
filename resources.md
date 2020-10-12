a list of resources beyond this wiki  

[todo: may have to split this and place a resources page in each category]  

note: try to order resources by putting the most grassrooted on top

**the best method may be to simply just ask friends or theory-oriented people what their most commonly shared and favorite resources are...**


## hangouts:
A list of physical and digital places where fighters are likely to be found.

### grassroots fighting game hangouts:
It’s likely a combination of:
- a group of local physical hangout spots (a friend’s home, an organizer’s home, a local game shop, a local arcade, a university common room...),
- a chat channel (irc, aim, teamspeak, steam, discord, etc.)
- a local-based forums (which includes the knowledge-base)
— this could be part of a larger forum (as in smashboards); a sub-forum

Nowadays, most of the communities moved from forums to chat channels (discord), though still keeping their forums, using them less frequently, more for things that should be written.


### international hangouts
#### international forums
these forums brought disparate grassroots communities together, usually collectivizing beneath a single game. They were also the OG place for heated discussions in the 90s and 2000s, making them possibly the best written source for [writings and discussions on theory](theory).
- [smashboards](https://smashboards.com/forums/), *the* smash forums; avoid the main site: it has a more commercial appearance, stick to the forums content; still hasn’t changed from old forums software to discourse
- [shoryuken](https://forums.shoryuken.com/), *the* forums for Street Fighter and possibly most traditional 2D fighting games; avoid the main site: it has become commercialized, full of click-bait articles, stick to the forums content; updated to discourse; try searching for ‘theory #fighting-games:fighting-game-discussion’
- ...

#### newer digital places (a mix of grassroots and uprooted, often suburban or remote, even international individuals, but at least still community-oriented)

  - [smashcords](https://smashcords.com/), by Lewdcario, attempts to gather public discord servers, especially grassroots / regional ones
  - [(traditional-)FGC discord compendium](https://docs.google.com/spreadsheets/u/0/d/1ac2nRBy0tTPz6k6heook5w8R7dDngutW8OkK5alhI7k/htmlview), a massive community made and maintained list of tfg discord servers, grassroots / regional servers from all over the world are listed and categorized
  - [public discord server search](https://disboard.org/servers/tag/fighting-games) (todo: find the official discord search link), you have to try various tags (melee, ssbm, smash; fgc, fighting-games; etc.) because the search function sucks and servers are limited to using 5 tags
  - [The People’s Server](https://discord.com/invite/RF99Chq), Scar’s server; Scar can be quite the conceptual minded commentator, therefore likely attracting like-minds
  - [Hoop Squad](https://discordapp.com/invite/hoopsquad); Sajam (‘n Tasty Steve?) ‘n squad’s server; Sajam is a more analytical game commentator, therefore also likely attracting like-minds
  - [Melee Newbie Netplay](https://disboard.org/server/722657815667146814), 1000+ online!
  - [Melee Training Room](https://disboard.org/server/589214248660631564), solely by the description, seems to have good morals and a friendly environment

#### research-oriented
  - [fighting game anarchy / dao of fighting](todo: get link) :)
  - [Fight Game Base](https://disboard.org/server/378323291854602240), as in database, seems to be documentation-oriented

#### making-oriented
  - [Weekly Game Jam](https://disboard.org/server/343313343773409282), 3000+ online, a general game-making server, surely can find people to make stuff with here and share game-making knowledge and tools with

### non-grassroots hangouts:
avoid these places! unless you only follow your real mostly local friends, these are more for fanboys/girls and/or people with egos
  - twitter
  - reddit
  - twitch
  - etc. non-grassroots oriented web software

## wikis
http://wiki.shoryuken.com/Shoryuken_Wiki!:Game_Directory
  - a list of most game-specific wikis (smashwiki, etc.)

http://wiki.shoryuken.com/Main_Page
  - a wiki for all traditional FGs

gamepedia.com/fandom.com
  - these just give data about the game. These are mostly for hardcore fanboys and fangirls, ew! Though, some of these wikis may contain frame data, referenced from elsewhere

https://en.m.wikipedia.org/wiki/Fighting_game
https://en.m.wikipedia.org/wiki/List_of_fighting_games
https://en.m.wikipedia.org/wiki/Fighting_game_community
  - lol. these were probably written by much later generations and probably need some love

## tourneys
local  
national / international / major

## making
### tools

#### video game-making
##### game engines
[itch.io game engines used list sorted by popularity](https://itch.io/game-development/engines/most-projects), a list of game engines used by itch.io game jammers sorted by most used / popular. This is also a very good place to see source code of various simple games, before they become too large or too abstracted (often unnecessary refactoring of code); this is probably **the quickest way to understand how a game is made**.

**the quickest way to make a game is to make it. Making a top-down 2D game such as a schmup is the best way that I know how to learn.**

a short list of video game engines, ordered by features / size, 
2D
  - custom game engine, **i’m guessing all of the great fighting games had engines built specifically for the game and even specifically for the target console; becuase of this there aren’t any good public fg specific engines [that I know of] [todo: make one!]**
  - Unity, Mono, C# or custom scripting language UnityScript preferred
  - Godot, Mono, custom scripting language GDScript preferred
  - Heaps, Haxe/HashLink
  - GameMaker, with and without programing, custom scripting language
  - Construct, no programming
  - HaxeFlixel, Haxe/native,
  - HaxePunk, Haxe/native, (also: Monocle Engine, Foster, blah, etc: by Matt Thronson, Noell Berry, ‘n crew)
  - MonoGame, Mono
  - M.U.G.E.N.?, lol

3D
  - custom
  - Unreal, C/C++?
  - Unity
  - Godot

##### software frameworks
these can be used or combined to help you make your own game engine

###### media frameworks, media layers, foundational frameworks, etc.:
these provide access to the platform’s input (controllers) and output (graphics)
  - SDL(2), C
  - SFML, C++
  - Lime, Haxe, uses SDL?
  - HashLink, Haxe, uses SDL

###### graphics back-ends
these provide access to the graphics api
  - GLFW, C?, very low-level?
  - BGFX, C?, high and low level?
  - Kha, Haxe, high and low level
  - OpenFL, Haxe, high-level flash-like api only?
  - NME, Haxe, high-level flash-like api only?