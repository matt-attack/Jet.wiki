To build a project one can simply run 'jet' followed by the name of the project like so:

    jet project_name

To specify the build configuration you want to use specify it after the project name as so:

    jet project_name configuration_name

If no build configuration is specified it defaults to the first one in the project file

To build the project in your current directory one can run:

    jet build

To run the included tests:

    jet runtests

Available command line options:

 -o 0/1/2/3: specifies compiler optimization level

 -f: forces recompilation of the project

 -t: prints the timing of various stages of the compilation

 -r: runs the created executable after compiling the program

 -ir: outputs output.ir with LLVM IR source in your build directory when building

 --target target_name: sets the compilation target as a triplet such as 'i686-pc-linux-gnu'

 --linker linker_command: sets the command for the linker you want to uses, defaults to gnu ld style usage for any custom linker

 --debug 0/1/2: specifies amount of debug information to output, 0 is none, 1 is line information, 2 is everything
