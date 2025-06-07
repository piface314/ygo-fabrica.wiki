## Fonts

YGOFabrica uses some font files to generate card pics from a card database. However, the official fonts may not be free, and thus cannot be published in a repository. If you're already on EDOPro Discord server, you can look for a pinned message in the `#card-scripting-101` channel that contains a download link to `ygofab-fonts.zip`.

Download that file, unzip it anywhere, and keep in mind the `fonts` folder that was extracted.

## Installing from a pre-built release

Downloaded a [pre-built release](https://github.com/piface314/ygo-fabrica/releases) according to your operating system (`.zip` is meant for Windows, `.tar.gz` for Linux), unzip it anywhere, and move that `fonts` folder to the YGOFabrica folder you just unzipped. You should now see `fonts` resting in the same directory as other files like `install`, `install.cmd`, `make.lua`, etc.

On Linux, make sure to have both [LuaJIT](http://luajit.org/install.html) and [libvips](https://github.com/libvips/libvips#install) installed and accessible on your PATH as `luajit` and `vips`, respectively. This can easily be done via your preferred package manager, e.g., using `apt`: `$ sudo apt install luajit libvips libvips-dev libvips-tools`. If they aren't present in your package manager, check their installation instructions in the previous links. Then run the `./install` script, it will install YGOFabrica to `~/.local/ygofab`. **Note:** The executable scripts are intalled at `~/.local/bin`, so make sure this folder is in your `PATH` to run the scripts.

On Windows, run the `install.cmd` script (you can just double click it), and it will install the program to `%LOCALAPPDATA%\YGOFarica`. If no errors show up, it's done!

In both cases, you can tell the install script the location of your EDOPro game folder, so that YGOFabrica already gets configured correctly. Like this, depending on your system (Linux/Windows respectively):

    $ ./install /path/to/edopro/game/folder
    > install C:\path\to\edopro\game\folder

However, it's not mandatory to do that now: you can [[configure|Configurations]] it later.

## Installing from source code

After [[building|Build]] YGOFabrica, you already have a folder with the program. Move `fonts` to that folder. Open a terminal in that folder and run the following commands with or without their optional arguments:

    $ luajit make.lua install [install-path]
    $ luajit make.lua config [game-path]

`install-path` is where YGOFabrica should be installed. If this argument is not provided, YGOFabrica will be installed at `~/.local/ygofab` on Linux, or at `%LOCALAPPDATA%\YGOFarica` on Windows.

`game-path` is the path to an EDOPro game folder, so that YGOFabrica knows where to sync project files to. If this argument is not provided, you can [[configure|Configurations]] it later.

If no errors show up, it's done!