In order to build YGOFabrica for Linux, follow these steps:

1. Install LuaJIT.
    - [Download](http://luajit.org/download.html) the current stable version, or latest development version.
    - As stated [here](http://luajit.org/install.html), extract the downloaded file anywhere, open your terminal in that folder, and run:
```
$ make && sudo make install
```
2. Install LuaRocks. (This is a shortened version of these [instructions](https://github.com/luarocks/luarocks/wiki/Installation-instructions-for-Unix))
    - Download the latest [LuaRocks release](http://luarocks.github.io/luarocks/releases/), choosing the `.tar.gz` package.
    - Extract anywhere, and open your terminal in that folder.
    - Run the following commands:
```
$ ./configure --lua-version=5.1
$ make
$ sudo make install
```
3. Install zlib. This can be done [manually](https://www.zlib.net/), but you can probably find it in your distro package manager. E.g., using `apt`:
```
$ sudo apt install zlib1g zlib1g-dev
```
4. Download YGOFabrica source code from the latest [release](https://github.com/piface314/ygo-fabrica/releases).
5. Extract anywhere and open your terminal in that folder.
6. Run:
```
$ luajit make.lua build
```
7. If no errors happened in any of these steps, you're done! Now, you should proceed to the [[installation instructions|Linux Install]].