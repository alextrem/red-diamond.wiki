# Clang and scan-build
For sure it is a good choice to use a static analyzer like [scan-build](http://clang-analyzer.llvm.org/scan-build.html) to check various issues before they end up in bug reports.

In many Unix distribution scan-build is installed with the clang package.

It also supports cross compiling, like we use.

    $ cd projects/red-diamond
    $ scan-build --use-cc <path-to-compiler>/arm-none-eabi-gcc make clean all

Follow the instructions where the output is stored and take a look with

    $ scan-view <path-of-the-output>