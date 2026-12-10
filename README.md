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

The heads-up display follows the final paper prototype:

- **Main menu (top left):** Suggest Places, Memories and Customize, stacked as small labels.
- **Right-aligned lists:** every list (places, memories, souvenirs, settings) sits on the right, next to the wheel on the right arm. The item in focus grows into a larger card with details, and the others stay small. Each list's title sits above it. One level down or deeper, the title capsule also shows the path to the list (for example `Settings › Companion`) in small gray text above the page name. To go back, double-click the wheel on the glasses, or (with hand gestures on) tap the title capsule, marked with ‹.
- **Apollo the companion:** stays in a fixed corner by default so it never blocks your path (can be set to Free, moved to another corner, dragged, or resized in Settings). Wears souvenirs you unlock. Apollo doesn't talk or show text.
- **Focus task 1, find a place to explore:** Suggest Places shows nearby spots ranked by My Interests. GO starts navigation with an AR path, a traditional arrow card, or Apollo walking ahead (Settings > Display > Navigation style). A Stop Trip button (with confirmation) is at the bottom right. Use the Trip simulator in the side panel to walk ahead or wander off route (you get a recalculating warning). On arrival you see "You've arrived!", a photo is saved to Memories, and themed souvenirs unlock.
- **Focus task 2, feel accompanied:** Memories lists past trips with Go again and Find similar. Customize lets you preview and equip unlocked souvenirs on Apollo.
- **Voice (simulated):** nothing shows in the lenses. Type what the wearer says in the Voice box in the side panel (or use the mic in Chrome). Try "Hey Apollo, I have 30 minutes" (a confirmation appears before places are suggested), "show my memories", or "call yourself Pip". Unknown requests show a short "not available yet" notice.
- **Settings (settings button on the right arm):** Companion (name and wake word, proactivity, position and size), My Interests (add, edit, delete tags), Display (brightness, text size, navigation style, units), Language, Safety & Privacy.
- **Glasses hardware:**
  - Power button (left): click to pause/resume AR, double-click to toggle hand gestures, hold to power on/off.
  - Wheel (right): scroll to move through a list, click to select, double-click to go back.
  - Settings button (right): open/close Settings.
  - Wear sensor: features pause when the glasses are taken off.

## Keyboard shortcuts

`J`/`K` wheel · `Enter` select · `Esc` back · `S` settings · `P` pause AR · `G` gestures · `O` power · `/` talk · `W` walk ahead · `X` wander off route

## Adding your own photos

1. Put an equirectangular panorama in `panos/`. A full 360° photo is 2:1 (for example 4096×2048).
2. Add an entry to `PLACES` at the top of the script in `index.html`. For a full 360° photo, leave out `haov`/`vaov`. For a partial panorama, set `haov` (degrees across) and `vaov` (degrees tall).

## Photo credits

All panoramas are by Joe Mabel, from Wikimedia Commons:

- More Hall Annex (UW Nuclear Reactor Building, demolished 2016): [CC BY-SA 3.0](https://commons.wikimedia.org/wiki/File:U_of_Washington_Nuclear_Reactor_Building_pano_01.jpg)
- University Temple (University Methodist Temple): [CC BY-SA 4.0](https://commons.wikimedia.org/wiki/File:Seattle_-_University_Methodist_Temple_pano_01.jpg)
- The Ave (Wilsonian Apartments, University Way NE): [CC BY-SA 4.0](https://commons.wikimedia.org/wiki/File:Seattle_-_Wilsonian_pano_01.jpg)

The photos are shown resized (3840 px wide) and unchanged otherwise.
