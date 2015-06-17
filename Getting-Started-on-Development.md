# General
1. [Fork](https://help.github.com/articles/fork-a-repo/) the [Repo](https://github.com/LastStandStudio/Last-Stand-Engine) on [GitHub](https://github.com).
2. [Clone]() *your* forked repo from either the...
  * Terminal / Git Bash
  * Github / Git GUI Application 

This part depends on your Operating System, because it is time to pick an IDE to work in. 
# [Clion](https://www.jetbrains.com/clion/)
This is the prefered IDE of use because it is Cross-Platform and easy to import to. to import just click the local folder named "Last-Stand-Engine" which should be your GitHub fork repo. Then Click Import Sources and **DO NOT** Overwright the CMakeLists.txt. 

# [Microsoft Visual Studio](https://www.visualstudio.com/) 
(For Windows Users). You should still build with CMake. 

# Text Editors!
If you have cannot get your hands on Clion or Visual Studio then the best thing you can do is use either [Atom](https://atom.io/) or [Sublime Text](http://www.sublimetext.com/) and just compile with Terminal.

## Building from Source
**All of the *successful* building this far has been on Linux using CMake (generating Makefiles then compiled with g++).** Windows is almost ready to be built off of, and OSX is still an unreachable platform for the developers.

Use this in Terminal(Unix) or Git-Bash(Win)
```
git clone https://github.com/LastStandStudio/Last-Stand-Engine
cd Last-Stand-Engine
mkdir Build
cd Build
cmake ..
make
./LastStandEngineDemo
```

or The One Line Wonder:

```
git clone https://github.com/LastStandStudio/Last-Stand-Engine && cd Last-Stand-Engine && mkdir Build && cd Build && cmake .. && make && ./LastStandEngineDemo
```

