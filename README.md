![Skating in Wildwood](assets/banner.svg)

**▶ [Play free](https://games.sensicode99.com/skating-in-wildwood/)** · 📱 Mobile ready · [MIT License](LICENSE) · [All SensiCode99 games](https://games.sensicode99.com)

# 🛹 Skating in Wildwood

An original lane-dodger browser game: you're skateboarding down the
Wildwood, New Jersey boardwalk — four lanes of planks, beach and ocean on
one side, shops and ride piers on the other — and absolutely everybody is
standing in your way.

**Play it here: [games.sensicode99.com](https://games.sensicode99.com)**

## How to play

You roll forward on your own; your only job is switching lanes and not
wiping out.

- **Switch lanes:** Arrow Up / Arrow Down, or W / S. On touch screens,
  swipe up/down or tap the top/bottom half of the boardwalk.
- **Dodge:** 🚶 tourists, 🧍 tour groups, 🚲 rental bikes (they come at
  you a little faster), and 🗑️ trash cans. One hit = wipeout.
- **🚃 Watch the tram car!** The famous boardwalk tram car takes up
  **two lanes**. When the **WATCH THE TRAM CAR!** banner flashes, you
  have a moment to get clear — then it rolls through.
- **Pickups:** 🍟 boardwalk fries (+10) and 🎟️ ride tickets (+25).
- **Style points:** skim past an obstacle one lane over for a
  **CLOSE ONE!** (+15).
- **Distance** is tracked in feet. Every **1000 ft** you pass a pier
  checkpoint (🎡) and the boardwalk speeds up a little — plus there's a
  slow, steady speed ramp the whole way.
- **Pause:** P or the Pause button.
- Your **best score** is saved in the browser (`localStorage`).

## Controls

| Action | Desktop | Mobile |
|---|---|---|
| Switch lane (up / down) | ↑ / ↓ arrow keys, or W / S | Swipe up / down, or tap the top / bottom half of the boardwalk |
| Start / restart | Enter | Tap the on-screen button |
| Pause | P | Pause button |
| Mute | M | 🔊 button |

## Tech note

One self-contained `index.html`: vanilla JavaScript and a `<canvas>`,
zero external assets, all art drawn with emoji and canvas shapes
(scrolling boardwalk planks, a generated shop skyline, the ocean, and a
slowly turning Ferris wheel). No build step, no dependencies, works
fully offline — just open the file in a browser. Silent by design.

Balance numbers (speeds, spawn gaps, tram frequency, points) live in one
clearly marked table at the top of the script — tweak them and reload.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 SensiCode99.

An original game. The tram-car warning banner is a text homage to the
real Wildwood boardwalk announcement every visitor knows by heart.
