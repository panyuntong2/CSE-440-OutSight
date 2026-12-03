# CSE-440-OutSight

Interactive mockup of an AR glasses companion app for CSE 440. The left side shows what the wearer sees through the lenses (a heads-up display over Google Street View, plus an animated companion, "Pip"). The right side shows the physical glasses and their buttons.

## Running it

Serve the folder locally, then open it in a browser:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

On first load the page asks for a Google Maps API key with the **Maps JavaScript API** enabled. The key is stored only in your browser's localStorage. You can also click **Try demo without it** to use a plain placeholder background.

> Don't commit API keys. Leave `CONFIG.apiKey` in `index.html` empty and use the in-page prompt instead.

## Features

- **Companion:** wanders around, talks in speech bubbles, can be renamed and recolored.
- **Talk / voice:** type or (in Chrome) speak commands such as "Hey Pip, tell me a joke", "where are we", "open explore" or "save this moment".
- **Explore:** jump to preset Seattle locations in Street View.
- **Memories:** save the current spot and revisit it later.
- **Glasses hardware:**
  - Power button: click to pause/resume AR, double-click to toggle hand gestures, hold to power on/off.
  - Scroll wheel: scroll to move the highlight, click to select, double-click to go back.
  - Settings button.
  - Wear sensor: features pause when the glasses are taken off.

## Keyboard shortcuts

`J`/`K` scroll · `Enter` select · `Esc` back · `P` pause AR · `G` gestures · `O` power · `S` settings
