# Elan & nVision 2026: The Last Ronin

An interactive, story-driven recap of **Elan & nVision 2026**, IIT Hyderabad's annual techno-cultural fest (9 to 11 January 2026). Its theme was *The Last Ronin*.

### ▶ [Open the live site](https://srimedha-aswatham.github.io/Elan_2026/)

Works best on a laptop with sound on. It also runs on phones.

![The opening duel](docs/duel.gif)

---

## What it is

The site retells the fest as a samurai story inspired by the 2026 theme reveal film. You don't scroll through a page; each scroll moves you to the next scene of the story.

1. **The duel**: the site opens with an animated sword fight between the Red Ronin and the Blue Shogun.
2. **The cave**: two students follow a lantern into a cave lit by lanterns.
3. **The prophecy**: a stone tablet carved with the prophecy from the theme reveal.
4. **The blood moon**: the festival town comes to life.
5. **The temple of Elan**: a 3D temple you can walk around, with every character standing inside it.
6. **Fusion Nite, Pop Nite, Indie Nite**: one scene for each of the three pronites, with photos and the acts that played.
7. **The crowd**: the crowd that filled the ground.
8. **The trials**: all 34 competitions, shown as prayer plaques on a shrine wall.
9. **The final bow**: the Ronin's last scene and the aftermovie.
10. **Credits and history**: partners, the core team, and every past edition's theme with its own mascot.

| | |
|---|---|
| ![Title scene](docs/hero.jpg) | ![Fusion Nite](docs/fusion.jpg) |
| ![The 3D temple](docs/temple.jpg) | ![Indie Nite](docs/indie.jpg) |
| ![Inside the temple](docs/temple2.jpg) | ![Through the years](docs/years.jpg) |

## How it's built

- **Three.js (r128)**: the main 3D world. It uses baked vertex lighting, instanced lanterns and crowds, bloom, and a film-grain and chromatic-aberration pass at the end.
- **A walkable 3D temple**: everything in the temple is built from code, including the torii tunnel, curved hip roofs, the five-storey pagoda, the koi pond and the arched bridge. Drag to look around, click to walk, or use WASD.
- **Snap-to-scene navigation**: one scroll or swipe moves the camera to the next scene along a curved path, then it settles. Keyboard and touch work too.
- **Character animation**: each character was drawn in several full poses. The site switches between them like anime keyframes, with afterimages and squash-and-stretch.
- **The duel**: 17 illustrated key frames, cut together with camera moves, impact frames, freeze-frames on each hit, slash arcs, sparks and screen shake.
- **Sound**: taiko, koto, wind, clashes and whooshes, all generated in the browser with the Web Audio API.
- **No build step**: the whole site is one `index.html` plus an `img/` folder.

The characters, key frames, mascots and decorations were generated with **Figma's AI image tools** in one fixed art style ("modern ukiyo-e meets anime key art"), then cut out and prepared in Python.

## Running it locally

```bash
git clone https://github.com/srimedha-aswatham/Elan_2026.git
cd Elan_2026
python3 -m http.server 8000
# open http://localhost:8000
```

## Credits and rights

Made by **Srimedha Aswatham** (Production & Pronites, Elan & nVision 2026 and 2027).

The **Elan & nVision** name, the *Last Ronin* theme, the fest photos and the event details belong to the Elan & nVision team at IIT Hyderabad. They are used here with the core team's permission. **They are not licensed for reuse.** The mascots for past editions were invented for this site and are not official Elan mascots.
