Because YGOFabrica is written in Lua - which is a scripting language -, its code doesn't need to be compiled for each platform. However, an adequate Lua interpreter (specifically LuaJIT) needs to be installed, and there are dependencies which need to be compiled. So, this guide is aimed at preparing a build environment for those dependencies, which will be used later to also run YGOFabrica itself.

Also, it must be emphasized that one of the main features of this tool - card pic generation -, depends on a library, libvips, that **only works on 64-bit operating systems**. As such, even though you _can_ build and install YGOFabrica even on a 32-bit system, trying to use that feature will result in an error. For those reasons, this guide assumes you're using a 64-bit system.

In general terms, you need the following software properly installed in your machine:
- [LuaJIT](http://luajit.org/download.html)
- [LuaRocks](https://github.com/luarocks/luarocks/wiki/Download)
- [zlib](https://www.zlib.net/)
- [libvips](https://github.com/libvips/libvips)

And after having LuaJIT, LuaRocks and vips available in your `PATH`, you should download the source code from the latest [release](https://github.com/piface314/ygo-fabrica/releases), unzip it, open your terminal inside the unzipped folder, and run:
```
$ luajit make.lua build
```

For detailed build instructions, follow one of these links, according to your platform:
- [[Linux|Linux Build]]
- [[Windows|Windows Build]]