<div align="center">

<img src="assets/icons/icon-192.png" width="96" alt="Ember Depths icon">

# Ember Depths

**A first-person 3D dungeon crawler that runs in your browser from a single HTML file.**

25 floors. Three bosses. One flame.

### [▶ Play it now](https://jgreene510.github.io/Ember-Depths/)

<sub>Designed by AI, Directed by John Greene</sub>

<img src="docs/screenshots/title-screen.jpg" alt="Ember Depths title screen" width="760">

</div>

---

## About

Ember Depths is a torchlit, raycast dungeon crawler in the spirit of the classic first-person RPGs, wearing an MMO-style interface: player and target frames, an action bar, a minimap and a chat log laid over a large 3D view.

Descend twenty-five floors, find the wand, learn fire, frost and storm magic, spend your gold with the merchant waiting at every staircase, and uncover the story behind the drake that haunts the keep.

- **No install, no build, no dependencies.** The whole game is `index.html`.
- **Fully offline-capable.** It makes no network requests at all.
- **Synthesized soundtrack.** Every sound effect and every music track is generated live with the Web Audio API. There are no audio files.
- **Plays with** keyboard and mouse, an Xbox 360 controller, or on-screen touch controls.

## Screenshots

| | |
|---|---|
| ![Exploring the first floor](docs/screenshots/exploring.jpg) | ![Casting storm lightning](docs/screenshots/storm-spell.jpg) |
| *Floor 1: torchlight, goblins and a wand to find* | *Storm lightning arcs from the wand to its target* |
| ![The merchant](docs/screenshots/merchant.jpg) | ![A bonus floor](docs/screenshots/bonus-floor.jpg) |
| *A merchant waits at every staircase* | *Bonus floors: no enemies, no traps, plenty of supplies* |

### Monsters

| | |
|---|---|
| ![Demon knight](docs/screenshots/demon-knight.jpg) | ![Shadow caster](docs/screenshots/shadow-caster.jpg) |
| *Demon knights guard the deeper floors (11+)* | *Shadow casters fire bolts from afar (13+)* |

### Bosses

| | | |
|---|---|---|
| ![The ember drake](docs/screenshots/boss-drake.jpg) | ![The possessed Princess](docs/screenshots/boss-princess.jpg) | ![The Evil Warlock](docs/screenshots/boss-warlock.jpg) |
| *Floor 10: the ember drake* | *Floor 20: the possessed Princess* | *Floor 25: the Evil Warlock* |

### The story

Three full cutscenes tell it, and they cannot be skipped, so you won't miss a word.

| | |
|---|---|
| ![The Princess is revealed](docs/screenshots/cutscene-princess-reveal.jpg) | ![The Warlock's shadow](docs/screenshots/cutscene-warlock-shadow.jpg) |
| *After the drake falls, its true master is revealed...* | *...and something far older is wearing her like a glove.* |
| ![The Princess is freed](docs/screenshots/cutscene-princess-freed.jpg) | ![The ending](docs/screenshots/cutscene-ending.jpg) |
| *Freed, she points the way to the Warlock.* | *The ending: the hero and the Princess walk out into the dawn.* |

## How to play

Find the stairs on each floor, fight what lies between you and them, and keep going down.

### Controls

| Action | Keyboard / mouse | Xbox 360 controller | Touch |
|---|---|---|---|
| Move / sidestep | `W` `S` / `A` `D` | Left stick | On-screen arrows |
| Turn | `Q` `E`, arrow keys, or mouse | Right stick | Drag the view |
| Strike | `Space` or left click | `RT` or `A` | Strike button |
| Cast spell | `F` or right click | `LT`, `B` or `X` | Cast button |
| Choose spell | `1` `2` `3` | `LB` / `RB` (or D-pad left / right) | Spell button |
| Pause | `P` | Back (Select) in play, Start to resume | Pause button |
| Character window | `C` | | |
| Mute | `M` | Back (Select) on menus and cutscenes | |
| Restart | `R` | | |

Click the game view to capture the mouse for mouse-look (`Esc` releases it).

### Magic

| Key | Spell | Notes |
|---|---|---|
| `1` | Fire | A fireball that bursts on impact and leaves enemies burning |
| `2` | Frost | A freezing shard that slows what it hits |
| `3` | Storm | Chain lightning that jumps between nearby enemies |

Find the wand on floor 1. Frost and storm turn up on the next two floors. Spells cost mana, and your wand grows in power as you find better ones.

### The merchant

A hooded merchant waits at the foot of every staircase. Spend gold on healing and mana draughts, sharper blades, better armor, extra health and mana, and brass keys for locked vaults. Your game is saved automatically every time the merchant's shop closes, and a **Continue** button appears on the title screen next time.

### The floors

| Floors | What to expect |
|---|---|
| 1 - 8 | Rats, goblins, skeletons, archers, acolytes, wraiths and ogres |
| **9** | **Bonus floor:** no enemies, no traps, a heap of supplies |
| **10** | **Boss: the ember drake** |
| 11 - 18 | Tougher monsters, plus demon knights (11+) and shadow casters (13+) |
| **19** | **Bonus floor** |
| **20** | **Boss: the possessed Princess** |
| 21 - 23 | The deepest halls |
| **24** | **Bonus floor** |
| **25** | **Boss: the Evil Warlock** |

Each boss has its own arena and its own music. The stairs are always placed far from where you start, so expect to explore.

### Tips

- Bonus floors have no enemies and no timer. Take your time and grab everything: they hold extra max health and mana, gold for the next merchant, and permanent weapon and armor upgrades.
- Archers and casters shoot from afar. Break line of sight or close the distance fast.
- Locked vault doors need a brass key. The merchant sells them.
- Trapped chests get more common the deeper you go.
- Keep moving in boss fights. The Princess and the Warlock both teleport and fire rings of bolts, and the Warlock summons the dead once he is hurt.

## Run it locally

Just open `index.html` in a modern browser. For the full experience (web app manifest and icons), serve the folder over HTTP instead:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Publish on GitHub Pages

1. Create a repository named **Ember-Depths** and upload everything in this folder (keep the folder structure).
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then save.
4. After a minute or so the game is live at **https://jgreene510.github.io/Ember-Depths/**

The included `.nojekyll` file tells GitHub Pages to serve the files exactly as they are.

## What's in the box

```
index.html               The entire game: code, art, sound and music
manifest.webmanifest     Web app manifest (name, colors, install icons)
favicon.ico              Browser tab icon (16, 32 and 48 px)
favicon.svg              Vector icon
apple-touch-icon.png     Home-screen icon for iOS
assets/icons/            PNG icons (16, 32, 48, 192, 512 and maskable 512)
assets/social-preview.png  Preview card for links shared on social sites
docs/screenshots/        Screenshots used in this README
.nojekyll                Tells GitHub Pages not to process the files
```

`index.html` also carries its own tab icon inline, so it still shows the flame icon when opened on its own.

## Technical notes

- Software raycaster drawn to a 2D canvas, with textured walls, floors and ceilings, depth-sorted sprites and per-floor color themes.
- All art (sprites, textures, cutscenes) is drawn in code. There are no image files in the game itself.
- Sound and music are synthesized in real time with the Web Audio API: a beat-accurate scheduler drives brass, strings, choir, plucks and drums, and the boss themes change tempo and intensity as the fight progresses.
- Progress is stored in your browser's `localStorage`. Clearing site data clears your save.
- The page names two typefaces (Pirata One and IBM Plex Mono) but bundles neither and loads nothing from the network, so it uses whatever fonts your system has (Georgia and a system monospace as fallbacks).

## Credits

**Designed by AI, Directed by John Greene.**

Play it here: **https://jgreene510.github.io/Ember-Depths/**

## License

No license has been chosen yet. Until one is added, all rights are reserved by the author.
