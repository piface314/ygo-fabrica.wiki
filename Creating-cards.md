As seen on the previous page, by using TOML, we can define cards in a way that YGOFabrica understands. This was the example of card that was given:

```toml
[[card]]
id = 102345678
name = "Fabrick Worker"
type = "monster effect pendulum"
```
Let's understand what's going on here. It's important to say that we're defining a `card`, because we can define other kinds of data, like archetypes and counters, but we'll see that in the next pages. So, the first thing you have to do to define a card is to specify that the next lines belong to a specific card. In the previous example, we're choosing not to give that card an identifying name. If you remember TOML rules to specify keys, you know that writing ``[[card]]`` denotes that what we're defining is just a `card` out of many others. You could, instead, give it a named key:

```toml
[card.worker]
id = 102345678
name = "Fabrick Worker"
type = "monster effect pendulum"
```
Currently there is no reason to do that. In a future release of YGOFabrica, this named key might be useful for upcoming features. For now, let's just use `[[card]]` every time we want to define a new one. If we want to add another monster here, our file would become:

```toml
[[card]]
id = 102345678
name = "Fabrick Worker"
type = "monster effect pendulum"

[[card]]
id = 102345679
name = "Fabrick Designer"
type = "monster effect pendulum"
```
This doesn't fully represent them, though. We still have to define their ATK, DEF, level, attribute, etc. So let's do this now, and using 100% unbalanced effects as well. The key-value pairs are meant to be intuitive, and notice that order here doesn't matter at all:
```toml
[[card]]
id = 102345678
name = "Fabrick Worker"
attribute = "earth"
race = "warrior"
type = "monster effect pendulum"
atk = 1200
def = 600
level = 3
pendulum-scale = 8
pendulum-effect = '''
If this card is destroyed: Destroy all monsters your opponent controls.'''
effect = '''
Once per turn: You can draw 1 card.'''

[[card]]
id = 102345679
name = "Fabrick Designer"
type = "monster effect pendulum"
attribute = "dark"
race = "spellcaster"
level = 5
pendulum-scale = 1
atk = 1200
def = 2400
pendulum-effect = '''
If this card is destroyed: Destroy all Spell/Trap Cards your opponent controls.'''
effect = '''
Once per turn: You can Special Summon 1 monster from your GY.'''
```
Remember that TOML accepts different ways to denote strings. Most of the time, using `""` or `''` to denote strings will work. In card effects, which can span multiple lines, it is recommended to use `''''''`, since it will interpret every character inside these triple apostrophes as literal characters, giving you freedom to type away.

Anyway, it looks almost done now. If you run `ygofab make` after this, though, and check the `.cdb` file, you'll see that the column `setcode` is `0`. But we want these cards to be members of the "Fabrick" archetype. Well, you could add the following line with an arbitrary value:
```toml
setcode = 0xf00
```
on both cards, but by doing so, you would have to write this same random numeric code on every card. This isn't very meaningful, and if one day you had to change that code, you'd have to edit this value on all your cards. To overcome that, check the next page.

## Card data
This is a description of each possible key-value pair that can appear on each `card`. Most of the times not all of them are going to be used.

The following table shows the name of each key, the kind of value expected (separated by comma, if more than one is accepted), and the `.cdb` table and column into which that value is turned.
| Key | Value type | Turns into | Meaning |
| --- | ---------- | ---------- | ------- |
| `id` | Numeric | `id` (every table) | Card id. |
| `ot` | CombinedString | `datas.ot` | Limit category (OCG, TCG, Anime, Custom, etc.) |
| `alias` | Numeric | `datas.alias` | Alias for this card, as in alternative artworks |
| `setcode` | Numeric | `datas.setcode` | Archetype code |
| `set` | CombinedString* | `datas.setcode` | Archetype code(s) |
| `type` | CombinedString | `datas.type` | Card type (Monster, Spell, Trap, etc.) |
| `atk` | NumericQ | `datas.atk` | Monster ATK |
| `def` | NumericQ | `datas.def` | Monster DEF |
| `link-arrows` | CombinedString | `datas.def` | Link Arrows for Link Monsters |
| `level` | Numeric | `datas.level` | Monster Level |
| `rank` | Numeric | `datas.level` | Rank for Xyz Monsters |
| `pendulum-scale` | Numeric, Numeric[] | `datas.level` | Pendulum Scale for Pendulum Monsters |
| `pendulum-scales` | Numeric, Numeric[] | `datas.level` | (Just the same as above, for convenience) |
| `link-rating` | Numeric | `datas.level` | Link Rating for Link Monsters |
| `race` | CombinedString | `datas.race` | Monster Type (Warrior, Spellcaster, etc.) |
| `attribute` | CombinedString | `datas.attribute` | Monster Attribute |
| `category` | CombinedString | `datas.category` | Effect category, for deck edit search |
| `name` | Text | `texts.name` | Card name |
| `effect` | Text | `texts.desc` | Generic card effect |
| `flavor-text` | Text | `texts.desc` | Flavor text for Normal Monsters |
| `pendulum-effect` | Text | `texts.desc` | Pendulum Effect for Pendulum Monsters |
| `strings` | Text[] | `texts.str1`, ..., `texts.str16` | Strings for in-game effects |
| `holo` | Boolean | `custom.holo` | If card should have a hologram or not |
| `setnumber` | Text | `custom.setnumber` | Card set number (like ABCD-EN012) |
| `year` | Numeric | `custom.year` | Part of the copyright notice |
| `author` | Text | `custom.author` | Part of the copyright notice |

### Values
This is what each of these "expected kinds of values" mean:
- Numeric: directly a number (e.g. `123`, `0xdead`), or a string that can be converted to a number (e.g. `"112"`, `"0xdead"`).
- NumericQ: the same as above, but it also accepts a string with a **q**uestion mark - `"?"`. That's why ATK and DEF are NumericQ.
- CombinedString: a string containing predetermined words separated by spaces, which can be combined together to make up a single meaning. E.g. "monster type effect xyz pendulum", in the context of card type, will represent an Xyz Pendulum Effect Monster. Order and letter case doesn't matter. In contexts where these words are compound (as in `race`, with Beast-Warrior or Winged Beast), you can use dashes or underlines, or just type the words together (like `"beast-warrior winged_beast"` or `"beastwarrior winged-beast"`, it's up to you). Also, you can specify the numeric code directly, if you want (* except for `set`).
- Text: a string with no special meaning.
- Boolean: just a boolean.
- Types with []: an array of that type. E.g., in `pendulum-scale`, nothing prevents you from choosing different values for each side of the Scales, just type `pendulum-scale = [1, 8]`, for example.

#### Values for CombinedStrings
The words accepted by the fields of CombinedStrings are predetermined. For `attribute`, `race`, `type`, `link-arrows`, `ot` and `category`, check the [`codes.lua`](https://github.com/piface314/ygo-fabrica/blob/master/lib/codes.lua) file, and you'll see each possible value. They are not localized, so they must be specified in English. As for `set`, that depends on the `set`s you define for the expansion. More information about that in the next page.

### `custom` table
You might have noticed that there are four additional columns in a table called `custom`. That table serves for the sole purpose of customizing your card proxies [[generated|Generating card images]] by `ygofab compose` or `ygopic`. It doesn't affect the game at all.