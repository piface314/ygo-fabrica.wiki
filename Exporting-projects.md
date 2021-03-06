Now suppose you've finished your project and want to share it to the community! Well, you could just run `ygofab sync`, copy that `.zip` it generates and send it away, but it's more practical to use the following command instead:

***
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="left" width="80px">

    $ ygofab export [-e <expansion> | -Eall] [-p <picset> |-Pall] [-o <output-pattern>] [--verbose]

Exports project files to a `.zip` suitable to be placed inside an `expansions` folder of an EDOPro game instance.

***

Here, both `expansion`s and `picset`s can be specified as `all`, allowing you to export all of them. This command is actually a generalized version of `ygofab sync`, since it allows you to specify an arbitrary output pattern as well, i.e., you can choose where that `.zip` will be placed, and with what name. By default, if `-o` is omitted, the output pattern is `./@e-@p.zip`. But wait, what do `@e` and `@p` mean? These are replaced by the `expansion` name and `picset` name, respectively. Here goes some examples:

- If you run `ygofab export -e blue-eyes -p hd` you'll get a file called `blue-eyes-hd.zip` in your project folder.
- If you have the `expansion`s `blue-eyes-en` and `blue-eyes-pt` configured as default, and `picset`s `anime` and `regular` as default, and you run `ygofab export`, you'll get 4 files in your project folder: `blue-eyes-en-anime.zip`, `blue-eyes-pt-anime.zip`, `blue-eyes-en-regular.zip`, `blue-eyes-en-regular.zip`.
- If you run `ygofab export -p anime -o /home/username/Desktop/@e.zip` you'll get 2 `.zip` files in the `/home/username/Desktop/` folder: `blue-eyes-en.zip` and `blue-eyes-pt.zip`.

> Note: before v2.0, `-o` flag could only specify an output **folder**, not an output **pattern**.

At last, if `--verbose` is specified, more detailed output logs will be shown.