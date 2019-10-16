## CMake Usage
CMake is a meta-build tool: it takes some files as input and produces a C++ build environment as its output. 

### Instructions (for any CMake/C++ project)
1. Run CMake GUI
1. Pick the C++ source directory for "Where is the source code"
1. Pick/create a directory for the build environment in "Where to build the binaries" (using the source directory here would produce an "in-source build"; it is discouraged)
1. Add any CMake variables to the cache if you would like to; their values will override any incoming variables of the same name
1. Click Configure and choose your generator of choice:
	1. **Visual Studio X** are multi-configuration generators that each create a `.sln` file
	1. **MinGW Makefiles** is a single-configuration generator that creates a `mingw32-make` compatible Makefile
	1. **Ninja** is a single-configuration generator that creates a `ninja` compatible file
	1. (Linux only) **Unix Makefiles** is a single-configuration generator that creates a `make` compatible Makefile
	1. A few other IDE project files are supported, like CodeBlocks, CodeLite, Kate, Sublime Text 2, etc
1. First-time configuration may take some time, depending on the project's scripts
1. Any new cache variables created will be highlighted in red in the GUI table
1. Modify variables as desired (eg, to change `CMAKE_BUILD_TYPE` for single-configuration generators)
1. Click Generate and observe the output (bottom section of the GUI window); it should say "Generating done" at the end
1. Attempt to troubleshoot / contact the repository owner if there are any configuration / generation errors
1. If generated an IDE project (like Visual Studio), you can click Open Project to directly open the solution
1. Else open the generated project file / source directory in your text editor / IDE of choice
1. Build using instructions in [Build Setup](Build-Setup)

## How it Works
C++ compilers operate on one translation unit at a time and produce machine code, ie binary that can be directly executed on a particular CPU architecture (in `MicroEngine`'s case, `x64` or `x86_64`), with the presence of a standard C++ runtime. CPU (, motherboard) and OS vendors cooperate to implement the C++ standard (and the STL) into a combined C Runtime, and thus individual implemenations vary, though they all provide identical interfaces (as required by the C++ standard). 

C++ source code has these dependencies in order to be built into a binary and successfully run:
1. C++ compiler (C++17 for `MicroEngine`)
1. C Runtime (also provides development headers like `vector`, `string`, etc)

C++ binary has the following constraints:
1. Can only run on its target machine
1. Requires a compatible C Runtime (with the one it was built using)

Popular (desktop) C/C++ runtimes are:
1. MSVCRT (Microsoft Visual C++ Runtime)
1. libstdc++ (GNU/Linux runtime)
1. mingw64 (Mininal GNU for Windows 64-bit)
1. libc++ (Apple Clang runtime)

Popular C++ compilers are:
1. VC++ (Microsoft Visual C++)
1. g++ (GNU/Linux)
1. clang++ (LLVM)

There is a third "orchestrator" component involved in large C/C++ projects - a tool that enables listing multiple source files scattered across a directory hierarchy, different compile flags/options, etc; it also keeps timestamps of built objects, so as to have minimal rebuilds (only rebuilt if the source file's timestamp is newer). This is sometimes called the `MAKE_PROGRAM` (in CMake), the "build tool", or simply "make". 

Popular build tools:
1. MSBuild (Microsoft)
1. make (GNU/Linux)
1. ninja (Relatively new, built for speed and concise output)

Each of these tools, compilers, linkers, operating systems, have their own (very long) user manuals and syntax, semantics, markup languages, methodologies, etc., and it is generally a bad idea to try to conquer them all by hand, for a multi-platform project. Meta-build tools come into play here to help: they provide an interface layer between C/C++ source files (used by everyone) and each individual build environment / toolset.

CMake's main features (for `MicroEngine`; it is capable of much more):
1. Exposes a scripting API to list all source files in simple text files
1. Provides a multi-platform GUI interface for collaborators to easily set up their build environment
1. Enables the generation of files that various build tools can recognise and use, as well as IDE project files
1. Attempts to detect the requested compiler and CRT and compiles some test files to confirm a suitable build environmemt
1. Sets up a cache so that it doesn't have to redo any of this again the next time, but instead just update a few files
1. Enables setup script to download and unzip SFML source once
1. Enables customisation of default build environment (required for MinGW / ninja)
1. Enables building SFML before `MicroEngine` as a link dependency
1. Provides a `ZERO_CHECK` build target, which has rules for the build tool to trigger CMake generation when a `CMakeLists.txt` (or a file it uses) changes
1. Provides an `ALL_BUILD` build target, which builds all targets defined in the CMake scripts
1. Throws meaningful errors if any configuration stage fails (or if scripts contain errors)
