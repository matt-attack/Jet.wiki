Every Jet program or library contains a project.jp file. This file specifies dependencies, build configurations, post/pre build steps and various other project properties. 
Here is an example for a library making use of most of the currently available options:


    requires: ../jetcore
    files: test.jet
    libs: "C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\lib\msvcrt.lib" 
    "C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\lib\oldnames.lib" 
    "C:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x86\kernel32.lib" 
    "C:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x86\uuid.lib"
    Lua.lib 

    headers: lua.h lauxlib.h

    [debug]
    prebuild: "echo prebuild;"
    postbuild: "echo postbuild;"
    config: "-f -r"