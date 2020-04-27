_This guide is currently incomplete._

In order to build YGOFabrica for Windows, follow these steps:

1. Install Visual Studio Developer Command Prompt x64.
    - Download and install [Visual Studio Community](https://visualstudio.microsoft.com/pt-br/free-developer-offers/). 
    - Along this guide, Visual Studio Developer Command Prompt x64 will be called VS terminal for short.
2. Install LuaJIT.
    - [Download](http://luajit.org/download.html) the current stable version, or latest development version.
    - As stated [here](http://luajit.org/install.html), extract the downloaded file anywhere.
    - Open VS terminal in the extracted folder.
    - Run `cd src` then `msvcbuild`.
    - ...
    - Add `luajit.exe` to your `PATH`.
3. Install LuaRocks.
    - Download the latest [LuaRocks release](http://luarocks.github.io/luarocks/releases/), choosing the package that matches this pattern: `luarocks-x.y.z-windows-64.zip`, where `x.y.z` is the latest version number.
    - Extract anywhere, and open VS terminal in that folder.
    - ...
    - Add `luarocks.exe` to your `PATH`.
4. Install zlib. [Guide](https://stackoverflow.com/questions/60140305/how-to-install-lua-zlib-with-luarocks-on-windows).
5. Download YGOFabrica source code from the [latest release](https://github.com/piface314/ygo-fabrica/releases).
6. Extract anywhere and open any command prompt (VS terminal or just `cmd.exe`) in that folder.
7. Run:
```
$ luajit make.lua build
```
8. If no errors happened in any of these steps, you're done! Now, you should proceed to the [[installation instructions|Windows Install]].