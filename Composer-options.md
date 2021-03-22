Both `ygofab compose` and `ygopic` run this moduled called Composer, which has a set of options/parameters that is common to both commands, but are specified in different ways. `ygofab compose` takes the values defined in `picset`s and passes them to Composer, while `ygopic` takes the arguments and flags passed directly in the command line to Composer. In the first case, use the name of each option in your `picset`s, while in the second case, use their names in flags like this: `--option` (e.g. `--size 256x`), except for `mode`, which is `ygopic` first mandatory argument. Here is a list with those options and their meaning.

## Options

- `mode`: defines which card pic mode should be used. Currently, YGOFabrica supports standard Yu-Gi-Oh! card layout (called `proxy`) and anime-style layout (called `anime`). This is the only option that is defined in `ygopic` without a flag.
- `size`: defines the dimensions of the final card pic. By assigning `<width>x<height>` as the value for this option, the final image width will be set to `<width>` and the final height will be set to `<height>`, so aspect ratio can be changed. If you want to limit size but keep aspect ratio, omit either `<width>` or `<height>` (e.g. `256x` will limit width to 256 px, `x300` will limit height to 300 px). If this option is not specified at all, the output image will be kept in its maximum size (694x1012 for `proxy` and 570x831 for `anime`).
- `ext`: defines the file extension used in the output, like `png` or `jpg`. Defaults to `jpg`.
- `artsize`: defines how card artwork should be fit inside the artwork box. Available values are `cover` (artwork will be scaled up until it covers the artbox completely), `contain` (artwork will be scaled down until it is contained in the artbox, and empty space will be filled with a blurred copy of the artwork) and `fill` (scales the image to exactly fill the artbox, breaking aspect ratio). Defaults to `cover`.
- `year`: defines an year to be used in `proxy` mode in the copyright line. Defaults to `1996`.
- `author`: defines an author to be used in `proxy` mode in the copyright line. Defaults to `KAZUKI TAKAHASHI`.
- `field`: if this is defined, for each Field Spell Card found, a field background image will be created in a subfolder `field`.
- `color-<type>`: Changes the color used for card names in `proxy` mode, according to the card `<type>`. The value of this option must be a color string in hex format. E.g., `#ffffff` for white. As you can imagine, the available options are: `color-token`, `color-spell`, `color-trap`, `color-normal`, `color-effect`, `color-ritual`, `color-fusion`, `color-synchro`, `color-xyz` and `color-link`.
- `locale`: defines the language used in card text, as already mentioned. Currently supported languages are English (`en`) and Portuguese (`pt`). If not set, interface locale is used.
- `holo`: defines if the hologram (that tiny sticker placed in bottom right corner of cards) should be placed in `proxy` mode. If not specified or if `true`, the hologram will be placed. If this is set to `false`, then the hologram is not placed.

Some of these options can be [[specified separately|Creating cards#custom-table]] for each card, and in that case, the specific value for that card takes precedence over the more general options.

## Examples
Here are some examples of the use of the same options for the different commands:

```toml
[picset.anime]
mode = 'anime'
size = '361x'
artsize = 'contain'
ext = 'jpg'
field = true
```

    $ ygopic anime /path/to/artwork /path/to/cdb /output/path --size 361x --artsize contain --ext jpg --field

This will produce anime-style pics, 361 px wide, in `.jpg`, with artwork completely contained in the art box, and any Field Spell Card will gain a background image.

---

```toml
[picset.hd]
mode = 'proxy'
ext = 'png'
locale = 'pt'
author = 'PIFACE'
year = 2021
color-effect = '#ffffff'
color-spell = '#ffffff'
color-trap = '#ffffff'
holo = false
```

    $ ygopic proxy /path/to/artwork /path/to/cdb /output/path --ext png --author PIFACE --year 2021 --holo false

This will create standard cards with most quality as possible, in `.png`, with the copyright line changed to "©2021 PIFACE", and the color for the names of Effect Monsters and Spell/Traps changed to white. Also, no hologram will be placed.