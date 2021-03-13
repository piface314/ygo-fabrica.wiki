First, let's make clear what are these strings. We're talking about those values present in `strings.conf`, a file found (in an EDOPro game folder) at `config/strings.conf` or `expansions/strings.conf`. It's where system strings, counter names, archetypes names, etc. are defined. Well, while creating custom cards one will probably want to define new archetypes, and sometimes counters too. And it would be nice to have a way to put their names on the game without having to manually create or edit that `strings.conf` file. That's exactly what this page is about.

When you use TOML to define your custom cards, you can define not only cards, but archetypes and counters as well. An archetype, however, is called a `set` (because originally you would have to edit the `setcode` column in `.cdb`, and because it's easier and faster to type just `set`). For both counters and sets, to define them you have create a new TOML file, or stick to the file you're already using for cards, and give them a `name` and a `code`. Extending the example project in the previous page, we will define the "Fabrick" archetype/`set` and a new counter, let's call it Production counter, it could be used in other cards. That would become:

```toml
[[counter]]
name = "Production Counter"
code = 0x12f

[[set]]
name = "Fabrick"
code = 0xf00
```

And that's pretty much it. That's enough to make the following lines:
```
!counter 0x012f Production Counter
!setname 0x0f00 Fabrick
```
in a `strings.conf` file associated with your `expansion`. It's located on `expansions/<expansion-name>-strings.conf`, in a way that when you [[sync your project to the game|Syncing with game]], those lines will be merged with `expansions/strings.conf` in the game folder (or that file will be created if it doesn't exist already).

There is one more thing to be said, though. Just as `card`s can be specified by giving them an identifier name, `set`s can be too. But in their case, there is a reason to do that. If you give it a name like this
```toml
[set.fabrick]
name = "Fabrick"
code = 0xf00
```
you can then use that name to tell which cards belong to that `set`. Like this:
```
[[card]]
id = 102345679
name = "Fabrick Designer"
set = "fabrick"
type = "monster effect pendulum"
attribute = "dark"
# [...]
```

And if you're familiar with custom card creation, you probably know that when a card belongs to multiple `set`s, you have to combine those `setcode` with some bit manipulation. With `ygofab make`, however, this is not necessary. You can define each individual `set`, give them an id, and then just write them in sequence, like this:
```
[set.guardian]
name = Guardian
code = 0x52

[[card]]
id = 10234680
name = "Gurdian Fabrick Worker"
set = "fabrick guardian"
# [...]
```

To sum it up, with this `set` feature, you don't have to combine `setcode`s manually, you specify it only once to allow you to change its code in a single place, if needed, and you don't have to remember the number, just the name.

In the next page, we'll see the last `ygofab make` feature, macros.