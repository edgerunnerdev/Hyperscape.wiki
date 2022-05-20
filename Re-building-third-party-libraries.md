# libvpx

1. Download a source zip from [https://github.com/webmproject/libvpx/releases](https://github.com/webmproject/libvpx/releases) 
2. Extract it to a [MSYS2](https://www.msys2.org) installation & run.
3. If this is a new installation, you'll need to do:
    
    ```jsx
    pacman -S diffutils make
    ```
    
4. Then:
    
    ```jsx
    ./configure --target=x86-win32-vs16 --as=yasm
    make
    ```
    
5. The resulting Visual Studio solution file will then be in e.g. `C:\msys64\home\edgerunner\libvpx-1.10.0`
6. Open the solution and choose the Release configuration.
7. Open the properties on the `vpx` project.
8. If `yasm.exe` (currently installed in `C:\yasm`) isn't in the PATH, add it to the project's `VC++ Directories → Executable Directories`.
9. Change the C/C++ Code Generation Runtime Library to `Multi-threaded (/MT)`.
10. Change the Windows SDK Version to a more recent version, such as 10.0.17763.0.
11. Change the Target Name to `vpxmt`.