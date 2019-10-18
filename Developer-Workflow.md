## First-Time Setup
1. Pick a build environment:
	1. Windows (x64):
		1. Visual Studio solution projects (2017/2019) using MSBuild and VC++/clang
		1. Visual Studio CMake (2019) using ninja and VC++/clang
		1. VSCode (or any text editor/CMake-supported IDE) with MinGW and g++
	1. Linux
		1. Make / ninja with g++ / clang
1. Follow the instructions in [Build Setup](Build-Setup) to clone the project and setup a build environment
1. Use `Tools/build.sh` to build multiple CMake output directories sequentially
1. Contact the repo owner if there are any errors / issues
1. Visit [CMake and C++ Builds](CMake-and-CPP-Builds) for more info on the topic

## Development Best Practices
### Project, Git and GitHub
1. Familiarise yourself with the [Project Layout](Project-Layout) (Directory Structure only) and [Coding Standards](Coding-Standards)
	1. Collaborators: Also the [Branching Strategy](Branching-Strategy)
1. Check out your appropriate branch before building:
	1. Collaborators: `dev` by default, unless working on a feature/hotfix/PR/etc
	1. Contributors: `master`
1. Never commit work directly in a persistent branch; create a user branch first
1. Keep user branches up to date with the changes in the trunk (the branch from which it originally diverged)
1. Request merging of completed work via Pull Requests, don't push directly to trunk branches
1. Always push branch deletions to `origin` too; similarly, `git fetch --prune` occasionally to delete stale remote branches (local checkouts of such branches will require manual deletions)
1. Avoid changing files in `Build/Resources/` once in the commit history; every change will bloat the repo size

### C++
1. Add new C++ headers/source files to the corresponding CMake file (`Source/Source.cmake` by default)
1. Always run `Tools/clang-format.sh` before committing final work
	1. (Win64) Download the `clang-format` executable from [here](https://llvm.org/builds/) (bottom of the page), copy it into `Tools` and rename it to `clang-format.exe`
1. Exploit `Tools/build.sh` to build multiple CMake output directories sequentially and ensure all build successfully
1. Explicitly define default constructors/destructors for classes in CPP files, in order to avoid confusing compiler complaints when attempting to forward declare `unique_ptr`s
1. Ensure all referenced STL headers are included in a CPP file; this will sometimes sneak through on Windows compilers and only be caught on Linux
1. Never store pointers obtained via handles beyond scoped blocks of code (`{ // obtain > use > out-of-scope }`)

## External Resources
* [Git SCM Book](https://git-scm.com/book/en/v2)
* [Cheat Sheet of C++11/14/17/20 features](https://github.com/AnthonyCalandra/modern-cpp-features)
* [YouTube - Programming Languages (playlist)](https://www.youtube.com/watch?v=vjtywpx2SDY&list=PL7141DE955793D3F0)
* [YouTube - Juice it or Lose it](https://www.youtube.com/watch?v=Fy0aCDmgnxg)
* Game Programming Patterns:
	* [Command](http://gameprogrammingpatterns.com/command.html)
	* [Subclass Sandbox](http://gameprogrammingpatterns.com/subclass-sandbox.html) - `GameObject`, `GameWorld`
	* [State (Machine)](http://gameprogrammingpatterns.com/state.html) - `GameWorld` functions a bit like a state machine
	* [Game Loop](http://gameprogrammingpatterns.com/game-loop.html) - Used pretty much as is
	* [Update Method](http://gameprogrammingpatterns.com/update-method.html) - `Tick(Time dt)`
	* [Object Pool](http://gameprogrammingpatterns.com/object-pool.html) - Useful for controlling large numbers of (identical) objects dynamically
