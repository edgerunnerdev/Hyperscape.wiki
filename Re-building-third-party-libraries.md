# libvpx

Requirements: [MSYS2](https://www.msys2.org) and [YASM](https://yasm.tortall.net).

1. Download a source zip from [https://github.com/webmproject/libvpx/tags](https://github.com/webmproject/libvpx/tags) 
2. Extract it to a MSYS2 installation & run.
3. If this is a new installation, you'll need to do:
    
    ```jsx
    pacman -S diffutils make
    ```
    
4. Then:
    
    ```jsx
    ./configure --target=x86_64-win64-vs16 --as=yasm && make
    ```
    
5. The resulting Visual Studio solution file will then be in e.g. `C:\msys64\home\edgerunner\libvpx-1.11.0`, called `vpx.sln`.
6. Open the solution and choose the Release configuration.
7. Open the properties on the `vpx` project and select the Release configuration.
8. If `yasm.exe` (currently installed in `C:\yasm`) isn't in the PATH, add it to the project's `VC++ Directories → Executable Directories`. You might need to rename the binary to `yasm.exe`.
9. Change the C/C++ Code Generation Runtime Library to `Multi-threaded (/MT)`.
10. Change the Target Name to `vpxmt`.
11. Select the Debug configuration.
12. If `yasm.exe` (currently installed in `C:\yasm`) isn't in the PATH, add it to the project's `VC++ Directories → Executable Directories`.
13. Change the C/C++ Code Generation Runtime Library to `Multi-threaded Debug (/MTd)`.
14. Change the Target Name to `vpxmtd`.
15. Build both the Debug and the Release configurations.
16. Copy the Debug files from e.g. `C:\msys64\home\edgerunner\libvpx-1.11.0\x64\Debug` to `Genesis\libs\libvpx-v1.11.0\lib\x64\Debug`.
17. Copy the Release files from e.g. `C:\msys64\home\edgerunner\libvpx-1.11.0\x64\Release` to `Genesis\libs\libvpx-v1.11.0\lib\x64\Release`.
18. Copy the headers from `C:\msys64\home\edgerunner\libvpx-1.11.0\vpx` to `Genesis\libs\libvpx-v1.11.0\include\vpx`.