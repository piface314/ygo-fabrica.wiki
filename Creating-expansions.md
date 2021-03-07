You already know how to configure your environment, you created a folder for your project with `ygofab new`, now let's start doing some actual work! Forget about opening SQLite databases, we'll see how to create those `.cdb` files without having to deal with SQLite viewers or numerical codes for card types, categories, race, etc. We'll use TOML to describe each card, in a textual way.

First of all, make sure you have configured an `expansion` in your project. Let's suppose this project is about remaking the already existing "Magician" archetype. So, it could have been created with `$ ygofab new magician`, then, in your `config.toml` you could write:
```toml
[expansion.magician]
default = true
recipe = []
```
To turn that into a `.cdb`, we must specify which files will be used to make it. Let's start with a single file, called `magician.toml`, placed in your project root folder. Write that file path into the `recipe` of the `expansion`:
```toml
[expansion.magician]
default = true
recipe = ['magician.toml']
```
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="right" width="80px">

> <br>
> 💡 Tip: use a good text editor to write all your TOML files and Lua scripts, so your workflow is unified. As mentioned [[here|Usage]], VS Code or Atom are recommended.
> <br>
> <br>

Now create that `magician.toml` file in your text editor, and type this:
```toml
[[card]]
id = 102345678
name = "Timegazer Magician"
type = "monster effect pendulum"
```
Don't worry about the details, they will be explained in the next page. For now, just save the file to use a new command:
***
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="left" width="80px">

    $ ygofab make [<expansion> | --all] [--overwrite | -ow]
Makes a card database out of a list of `.toml` files describing those cards. Also creates a `strings.conf` file and script templates, if necessary.
***
Since the `expansion` named `magician` is configured as default, all you have to do is run:

    $ ygofab make

Once you do that, you'll see a new file at `expansions/magician.cdb`. You could open it with an SQLite viewer, but let's see it directly in game. There is a command to [[sync|Syncing with game]] your project to the game. Make sure you have a [[gamedir|Configurations#gamedir]] configured, then run:

    $ ygofab sync

Open your EDOPro, and look for "Timegazer Magician" in the deck edit menu, you'll see your card there, lacking most of its relevant data like ATK, DEF, level, effect, etc. But it's there, and in the next page you'll get to know the details of how to completely describe a card, and some cool features to help you with that.

Besides making the `.cdb` file, you can see that in the `script` folder of your project, a `c102345678.lua` file was created too. `ygofab make` creates a script template for each card, if it doesn't exist already and if the card is not a Normal Monster. If the card is a Spell or Trap, the inital template comes with a generic "activate" effect as well. For now, we haven't defined any counters or sets (archetypes) yet, but if we had done so, this command would have also created the file `expansions/magician-strings.conf`.

Note that if you run this command without any arguments as we did now, it will make all default `expansion`s. If you specify an `expansion`, only that one is used. And if you use `--all`, all `expansion`s will be used. Finally, the flag `--overwrite`, or `-ow` for short, is meant to tell the command to overwrite the `.cdb` file as a whole, instead of just adding/editing data. Why? Suppose you removed the description of some cards. They are still in the `.cdb`, but you don't want them there anymore. Use `-ow` and YGOFabrica will delete cards that are no longer in your TOML.

Keep in mind this sequence of steps: add a file to the `recipe` if needed, put your data in those files, run `ygofab make`, run `ygofab sync`, and you'll see them in the game. Now let's dive into how to [[create cards|Creating cards]].