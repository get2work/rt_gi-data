# Third-party material in this data pack

Most of this pack is Genshin Impact game content (pictures, names and numbers), owned by HoYoverse. This project is not
affiliated with or endorsed by HoYoverse, HoYoLAB or the sites named below. We know of no licence that covers
redistributing that content; it is included only so the script can show it, for the red team's research use. Where it
came from, as recorded by the tools that fetched it:

## HoYoLAB interactive map data

`assets/map/` - the pin, region and label tables (`*_points.tsv`, `*_regions.tsv`, `labels.tsv`, `maps.tsv`) and the
label icons (`assets/map/icons/`), from HoYoLAB's interactive map API (`sg-public-api-static.hoyolab.com`, the `ys_obc`
map). The icons were cleaned (backgrounds cleared, premultiplied); the tables were re-written into these TSV files. The
`Map_*` chest and Seelie pictures in `assets/icons/` come from the same map labels.

The map pictures (tiles) are NOT in this pack and are not redistributed: the script downloads them at run time into
`cache/map/` from HoYoLAB's map CDN (`act-webstatic.hoyoverse.com/map_manage/map/...`, converted to PNG by that CDN's
`x-oss-process=image/format,png`), with each map's description (`map/info`) from `sg-public-api-static.hoyolab.com`.

## Game icons

`assets/icons/` - item, material, monster and animal icons, `elements/` (the game's element icons) and the cosmetics
cards in `costumes/`, `weapon_skins/` and `gliders/` are the game's own UI pictures, downloaded from gi.yatta.moe and
enka.network, which host them. Not from there: `ESP_*.png`, drawn for this project, and the Lucide tab icons below.

## Tables derived from the game's data

`names/names_en.tsv` (English names by id) and `assets/inventory/static.tsv` (characters, weapons, artifact sets and
stats for the inventory export) are built from the game's own data tables as published in the DimbreathBot/AnimeGameData
repository on GitHub. `names/names_table.tsv` and `names/names_custom.tsv` are curated by the team; the names in them
are the game's.

## Perception logo

`assets/logo.png` is the logo of Perception, the host the script runs in, shown in the menu's footer.

## Lucide icons (ISC)

`assets/icons/ui/tab_*.png` are rasterised from Lucide's `sword`, `globe`, `eye`, `sparkles`, `sliders-horizontal`,
`palette` and `users` icons (lucide-static 1.88.0, https://lucide.dev), unmodified apart from rendering them white at fixed sizes.

```
ISC License

Copyright (c) 2026 Lucide Icons and Contributors

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
```

None of the seven is in Lucide's list of icons derived from Feather, so Feather's MIT notice does not apply to them.
