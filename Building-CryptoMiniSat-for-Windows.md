The recommended way to build this library is with the [Haskell Tool Stack](https://www.haskellstack.org). It follows how to build [CryptoMiniSat](https://github.com/msoos/cryptominisat) on Windows in the same environment to link it with this library.

For Windows stack comes with an MSYS2 environment (a cygwin fork). MSYS2 provides build tools and libraries in a package system. Commands prefixed with "stack exec -- " are executed in this MSYS2 environment, but MSYS2 is also used for the other stack commands e.g. "stack build". It is recommended to update MSYS2, since stack comes with an old MSYS2 version.
First check the version of the MSYS2 package manager and proceed [accordingly](https://github.com/msys2/msys2/wiki/MSYS2-installation#iii-updating-packages). For example:
```
> stack exec -- pacman --version
> stack exec -- pacman -Sy
> stack exec -- pacman --needed -S bash pacman pacman-mirrors msys2-runtime
Close all command prompts when done and reopen it
> stack exec -- pacman -Suu
Close all command prompts when done and reopen it
> stack exec -- pacman -Suu
> stack exec -- pacman -Sy pkg-config
```
The documented way to build CryptoMiniSat on Windows is natively with MSVC. GHC uses the MinGW compiler to compile C/C++ sources on Windows by default. To compile CryptoMiniSat with MinGW instead, the hidden CROSS_COMPILE flag needs to be added. CMake and Make provided as MSYS2 packages will be used instead of the Microsoft build platform. Also to link it with this library, CryptoMiniSat needs to be built statically with the IPASIR flag.
```
> cd C:\
> stack exec -- pacman -Sy make
> stack exec -- pacman -Sy mingw-w64-x86_64-cmake
> stack exec -- git clone https://github.com/msoos/cryptominisat.git
> cd cryptominisat
> REM Prepend cross-compile flag to CMakeLists. Might use an editor instead
> echo add_definitions(-DCROSS_COMPILE) > temp.txt
> type CMakeLists.txt >> temp.txt
> type temp.txt > CMakeLists.txt
> mkdir build
> cd build
> stack exec -- cmake -G "MSYS Makefiles" -DSTATICCOMPILE=ON -DIPASIR=ON ..
> stack exec -- make libcryptominisat5 ipasircryptominisat5
> cd lib
> stack exec -- mv libcryptominisat5win.a libcryptominisat5.a
> stack exec -- ls
libcryptominisat5.a  libipasircryptominisat5.a
```
Finally this library can be built depending on CryptoMiniSat:

    stack build --extra-lib-dirs=C:\cryptominisat\build\lib --extra-include-dirs=C:\cryptominisat\build\cmsat5-src

When deploying your program, libstdc++-6.dll and libgcc_s_seh-1.dll have to be in path. You can confirm this with:

    stack exec -- ldd <your_binary>

You can find them in this folder, which is in path for the MSYS2 environment:

    C:\Users\<username>\AppData\Local\Programs\stack\x86_64-windows\ghc-8.0.2\mingw\bin