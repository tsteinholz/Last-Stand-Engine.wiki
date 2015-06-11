This article is for how the engine works on a technical level, because with a better understanding of the Engine's Works means better work can be created by others with and for The Engine. 

<h1>Low Level Stuff ( Platforms and OpenGL )</h1>

Last Stand Engine uses OpenGL using the [SDL2 Library](https://www.libsdl.org/) to manage the very low level type of code. This Engine is going to be optimized the most for Linux with SteamOS/Debian and Arch Linux in mind for the most part. Due to the open source nature of this project, building packages for other distributions is not difficult. Windows and OSX support will also be important, but due to no access to a Macintosh or and programmer using OSX, The OSX version might be delayed considerably. This Engine does not have ANY mobile support planned at all. For Mobile Development, there are many alternatives that force you almost solely on a Macintosh ( to work on iPhones ) and it just wouldn't make sense to go into the mobile market and already limit yourself in half ( probably more ). While it is not impossible that mobile will be supported in the future, it will be a long time if ever dependent on many factors.

Platform Priorities
1. Linux ( The Future for PC Gaming )
2. Windows ( Popular PC Gaming Platform )
3. Macintosh ( No Access to Macintosh )
4. Mobile ( Probably not going to support )

<h1>Initializing</h1>

Game Loop
