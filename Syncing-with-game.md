So, you have your nice project going well, and you want to see it in action, see how it appears in the game, test your scripts, etc. This is where the next command comes in:
***
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="left" width="80px">

    $ ygofab sync [-g <gamedir> | -Gall] [-e <expansion>] [-p <picset>] [--no-string] [--verbose]

Places project files in a `.zip` file and copies it into a game folder, also merging the `strings.conf` associated with the `expansion` with the `expansions/strings.conf` file inside that game folder.

***

As with other commands, if a `gamedir`, or an `expansion` or a `picset` is not specified, default values will be selected. Note that only with `gamedir` its `all` version can be specified, i.e., you can choose to sync your project files with all your configured `gamedir`s (or all the default ones, if flags `-g` and `-Gall` are omitted), but only one `expansion` and one `picset` can be used for that.

If `--no-string` is specified, then `strings.conf` won't be synced. If `--verbose` is specified, a more detailed output log will be shown as files are placed in the `.zip`.

And that's pretty much it. After running this command, you'll see your cards in the deck edit menu, and use them as you wish.
