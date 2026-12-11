# The Fable Club assets

Art, marks and illustrations used across The Fable Club's sites and events, grouped by project and theme. Take files from here instead of copying them between repos.

```
brand/
  marks/            logo marks and favicons (SVG)
  raster/           logos and banners (JPG)
fable-site/
  illustrations/    the line illustrations on thefableclub.com
blindbuild/
  christmas/
    kit/            K01–K24: hand-drawn Christmas pieces (SVG, some with CSS animation)
    site/           the art the Blind Build site uses: candle, snowman, stocking, sleigh, village
    scenes/         spin-sequence.html: the sleigh spin animation as a standalone page
    sounds/         sleigh-bells.mp3 (CC0, credits alongside)
```

## Blind Build Christmas kit

Flat shapes in the Blind Build palette, so they sit together:

| Token | Hex |
| --- | --- |
| forest | `#2c3a31` |
| pine | `#5b6b5c` |
| clay | `#c4643b` |
| peach | `#f6dccb` |
| cream | `#f6efe7` |
| gold | `#e2b46b` |
| ink | `#1e2621` |

The `kit/` files are 300×170 and some include a small `<style>` block: lights twinkle (`.tw`), ornaments swing (`.sw`) and steam floats (`.fl`). All of these stop for visitors who set reduced motion. If you only want a still image, delete the `<style>` block.

`site/` files are snapshots of the React components in the Blind Build repo (`src/components/`). The live versions animate with Motion; these are the resting poses.

`scenes/spin-sequence.html` runs on its own: open it in a browser and press Spin. The sleigh bells are synthesised in the browser, so there are no audio files.

## Adding things

- Put files under the project they were made for, then a theme folder if the project has more than one look.
- Use lowercase, hyphenated file names. Prefix numbered sets (`K01-…`) so they sort.
- SVG first. Keep raster images under 500 KB and give the source size in the commit message.
- Don't commit anything you don't have the rights to. Note the licence next to anything from a stock site.
