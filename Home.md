Welcome to the Clang-tutorial wiki!

# Useful Links #
## Reference ##
1. [LLVM Doxygen](http://llvm.org/doxygen/annotated.html)
2. [Clang Doxygen](http://clang.llvm.org/doxygen/annotated.html)
3. [Clang Internals](http://clang.llvm.org/docs/InternalsManual.html)
4. [LLVM CommandLine](http://llvm.org/docs/CommandLine.html)
5. [LLVM Programmers Manual](http://llvm.org/docs/ProgrammersManual.html)
6. [Clang tooling options](http://clang.llvm.org/docs/Tooling.html)

## Tips and Tricks ##
1. [Debugging Clang](http://loarabia.tumblr.com/post/1189013195): Clang's driver spawns a new copy of itself. So start debugging the main process, then in a new terminal call `gdb --wait clang`. Note also that even if you're debugging clang++, it calls back into clang so its still `gdb --wait clang`. (_Note: I've had issues on OS X 10.7.2 getting this technique to work -- see the [alternative](https://github.com/loarabia/Clang-tutorial/wiki/Alternative-Debugging-Technique) below_)
2. [Alternative Clang Debugging Technique](https://github.com/loarabia/Clang-tutorial/wiki/Alternative-Debugging-Technique)
3. [Figuring out Clang's library link order](https://github.com/loarabia/Clang-tutorial/wiki/Link-order-of-Clang's-Libraries)

## Tutorial ##
1. [Original Tutorial](https://github.com/loarabia/Clang-tutorial/wiki/TutorialOrig)