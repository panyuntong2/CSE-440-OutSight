# CSE-440-OutSight

Interactive mockup of an AR glasses companion app for CSE 440. The left side shows what the wearer sees through the lenses: a heads-up display over panoramic photos around the University of Washington, plus Apollo, an animated shima enaga (a tiny white long-tailed tit) who keeps you company. The right side shows the physical glasses and their buttons.

**Live demo:** https://panyuntong2.github.io/CSE-440-OutSight/

## Running it locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

No API keys or accounts needed. The panoramas are stored in `panos/` and shown with [Pannellum](https://pannellum.org/) (MIT license, in `vendor/pannellum/`).

## Features

- **Apollo the companion:** hops around, talks in speech bubbles, can be renamed and given different feather colors.
- **Talk / voice:** type or (in Chrome) speak commands such as "Hey Apollo, tell me a joke", "where are we", "open explore" or "save this moment".
- **Explore** (top-left menu): fly to other panoramas around campus. Drag the view to look around.
- **Memories:** save the current spot and view direction, and revisit it later.
- **Settings page:** pops up when the settings button on the glasses is pressed, and closes when it's pressed again.
- **Glasses hardware:**
  - Power button: click to pause/resume AR, double-click to toggle hand gestures, hold to power on/off.
  - Scroll wheel: scroll to move the highlight, click to select, double-click to go back.
  - Settings button: open/close the settings page.
  - Wear sensor: features pause when the glasses are taken off.

## Keyboard shortcuts

`J`/`K` scroll · `Enter` select · `Esc` back · `P` pause AR · `G` gestures · `O` power · `S` settings

## Adding your own photos

1. Put an equirectangular panorama in `panos/`. A full 360° photo is 2:1 (for example 4096×2048).
2. Add an entry to `PLACES` at the top of the script in `index.html`. For a full 360° photo, leave out `haov`/`vaov`. For a partial panorama, set `haov` (degrees across) and `vaov` (degrees tall).

## Photo credits

All panoramas are by Joe Mabel, from Wikimedia Commons:

- More Hall Annex (UW Nuclear Reactor Building, demolished 2016): [CC BY-SA 3.0](https://commons.wikimedia.org/wiki/File:U_of_Washington_Nuclear_Reactor_Building_pano_01.jpg)
- University Temple (University Methodist Temple): [CC BY-SA 4.0](https://commons.wikimedia.org/wiki/File:Seattle_-_University_Methodist_Temple_pano_01.jpg)
- The Ave (Wilsonian Apartments, University Way NE): [CC BY-SA 4.0](https://commons.wikimedia.org/wiki/File:Seattle_-_Wilsonian_pano_01.jpg)

The photos are shown resized (3840 px wide) and unchanged otherwise.
