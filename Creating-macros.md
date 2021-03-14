And here's the last feature that `ygofab make` supports, the usage of macros. What are those? That name is borrowed from C/C++ macros (`#define`), and they work here in a similar way. Macros are pieces of text represented by a name, i.e., type some text once, and refer to it in many places by just its name.

This is still too abstract, right? Think of the following situation. Many cards have a "hard once per turn" effect, written like this: `You can only use 1 "Card Name" effect per turn, and only once that turn.` We could turn that into a macro, so we don't have to copy/paste that long line over and over again. We could call it `HOPT` (hard once per turn) and define it like this:
```toml
[macro]
HOPT = '''You can only use 1 "Card Name" effect per turn, and only once that turn'''
```
Now we could put it in a card effect. But how? All you have to do is to type `${}` and put the macro name inside the braces:
```toml
[[card]]
id = 102345681
name = "Fabrick Test"
set = "fabrick"
type = "spell continuous"
effect = '''Target 1 card your opponent controls: Destroy it. ${HOPT}.'''
```
You might have notice, however, that the `"Card Name"` in the macro won't change. Well, fortunately, a macro can receive text as arguments (like a function) and use them in specific parts of it own text, denoted by `$1` (meaning the first argument), `$2` (second argument), an so on. It might have no arguments as well, as already seen. To separate arguments, any special character can be used, except for `$`, `{` and `}`. `|` can be used most of the time, since card text does not usually include it. So let's change that:
```toml
[macro]
HOPT = '''You can only use 1 "$1" effect per turn, and only once that turn'''

[[card]]
id = 102345681
name = "Fabrick Test"
set = "fabrick"
type = "spell continuous"
effect = '''Target 1 card your opponent controls: Destroy it. ${HOPT|Fabrick Test}.'''
```

Now, this way, that effect will be transformed into `Target 1 card your opponent controls: Destroy it. You can only use 1 "Fabrick Test" effect per turn, and only once that turn.` Other examples of repetitive text that could be replaced by macros are the effects of Spirit, Toon, Gemini, or Union Monsters, or your custom archetypes could have a common effect as well.

Macros can be used anywhere a string is accepted, even inside other macros. Recursion in macros is allowed, but it can't be cyclic (i.e. two or more macros depend of each other mutually), otherwise the final text cannot be produced.