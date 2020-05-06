In order to build YGOFabrica for Windows, follow these steps:

1. Install Visual Studio Developer Command Prompt x64.
    - Download and install [Visual Studio Community](https://visualstudio.microsoft.com/pt-br/free-developer-offers/). 
    - Along this guide, Visual Studio Developer Command Prompt x64 will be called VS terminal for short. Also, always run VS terminal as administrator to avoid write permission issues.
2. Install LuaJIT.
    - [Download](http://luajit.org/download.html) the current stable version, or latest development version.
    - As stated [here](http://luajit.org/install.html), extract the downloaded file anywhere.
    - Open VS terminal in the extracted folder.
    - Choose a suitable folder to place LuaJIT, e.g. `C:\Program Files\LuaJIT`. 
    - Run the following commands, then add `C:\Program Files\LuaJIT` (or whatever folder you chose) to your `PATH`.
```
> cd src
> msvcbuild
> xcopy . "C:\Program Files\LuaJIT" /s/h/e/k/c/y/i
```
3. Install LuaRocks.
    - Download the latest [LuaRocks release](http://luarocks.github.io/luarocks/releases/), choosing the "legacy Windows package, includes Lua 5.1", it matches this pattern: `luarocks-x.y.z-win32.zip`, where `x.y.z` is the latest version number.
    - Extract anywhere, and open VS terminal in that folder.
    - Run the following command, using the path you chose for LuaJIT. 
```
> install.bat /INC "C:\Program Files\LuaJIT" /LIB "C:\Program Files\LuaJIT" /BIN "C:\Program Files\LuaJIT" /LV "5.1"
```
3. 
    - LuaRocks will output some values that should be added to environment variables. However, you only have to add _all of_ those values if you want a fully functional LuaRocks installation. For YGOFabrica only, you just have to add `C:\Program Files (x86)\LuaRocks` to your `PATH`.

4. Install zlib.
    - Download [zlib latest version](https://www.zlib.net/). When this guide was written, [zlib 1.2.11](https://www.zlib.net/zlib1211.zip) was the latest version.
    - Extract anywhere.
    - Open VS terminal in the extracted folder.
    - Create a subfolder called `build`, and `cd` into that folder.
    - Run the following commands (note that `C:\external` will be created as a folder containing the compiled library):
```
> cmake .. -DCMAKE_INSTALL_PREFIX=C:\external
> msbuild /p:Configuration=Release INSTALL.vcxproj
> copy "C:\external\lib\zlibstatic.lib" "C:\external\zlib.lib"
```
5. Install libvips.
    - Download the latest [libvips release](https://github.com/libvips/libvips/releases/), choosing the package that matches this pattern: `vips-dev-w64-web-x.y.z.zip`, where `x.y.z` is the latest version number.
    - Extract the downloaded file anywhere. You could extract to `C:\Program Files\vips`, like the previously installed software, but it's up to you.
    - Add the `bin` subfolder to your `PATH`. E.g., if you extracted the contents of the downloaded file to `C:\Program Files\vips`, you should add `C:\Program Files\vips\bin` to your `PATH`.
6. Download YGOFabrica source code from the [latest release](https://github.com/piface314/ygo-fabrica/releases).
7. Extract anywhere and open VS terminal in that folder.
8. Run:
```
> luajit make.lua build
```
9. If no errors happened in any of these steps, you're done! Now, you should proceed to the [[installation instructions|Windows Install]].