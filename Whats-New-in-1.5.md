It has been a little bit since the last MOAI release, and the main branch has had a lot of work done.

First the big things:

### Feature merge from Zipline
* Massive rework of the garbage collection system to simplify object tracking. This solved one of the few remaining moai crashes
* Reworking of the AKU Modules API. All of the modules (box2d,chipmunk,untz) are using the same api and are linked with the host-modules project instead of the host. This allows people to create custom hosts without having to generate an #ifdef soup. The #ifdef soup is all tucked away in aku-modules and a host developer only needs to link against it and call the 4 methods it needs.
* Patrick got sick of working with GLUT and created a SDL host in host-sdl folder
* A flag to MOAIAction to disable its auto-stop on no children

### A New Build System
The gc changes and massive merge from zipline broke a lot of the build files (ios, osx projects, android make files, vs solutions). Turns out merging xcodeproj and sln files is a royal pain. The solution files and project files were ditched and the following added:
* The CMake build system that was in place for the linux and blackberry hosts was extened to include all hosts
* Luajit support was added to all platforms (via cmake scripts)
* create-project-* scripts were created that allows you to generate vs2008->vs2013 and xcode project files.
* Changes to a project can be recorded once in the relevant cmake script and all platforms should work instead of maintaining 6+ build configs
* Plugin support was added for installing modules which are outside the moai sdk (other repos)
* Custom host support was added for compiling a host outside of the moai sdk repo

### Miscellaneous Features
* Vector Pathfinding (MOAIVecPathGraph)
* Box2D Closest Raycast Exposure

... todo add more ...