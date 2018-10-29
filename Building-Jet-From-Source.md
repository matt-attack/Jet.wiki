In order to build the Jet compiler from source you will first need to download LLVM 6.0 from [http://releases.llvm.org/6.0.1/llvm-6.0.1.src.tar.xz](http://releases.llvm.org/6.0.1/llvm-6.0.1.src.tar.xz).

`wget http://releases.llvm.org/6.0.1/llvm-6.0.1.src.tar.xz`

Extract it somewhere and cd into the directory then run:

`cmake --build .`

You can then clone Jet and build it in a similar fashion.

```
git clone https://github.com/matt-attack/Jet.git
cd Jet
cmake --build .
```

If it has trouble finding LLVM (as is usual on windows) you may have to change the HINT path on line 7 of the CMakeLists.txt where it tries to find_package LLVM to the actual path to your LLVM folder.




