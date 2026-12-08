<div align="center">

<img src="images/logo.png" alt="Tamagotchi Paradise logo" width="300">

# Paradise Planner

**Plan your Tamas' growth, preview their babies, and map your family trees!**

![HTML](https://img.shields.io/badge/HTML-single%20file-e34f26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![No build step](https://img.shields.io/badge/build%20step-none-3fb950?style=flat-square)
![Fan project](https://img.shields.io/badge/unofficial-fan%20project-ff82b5?style=flat-square)

<img src="docs/banner.png" alt="Mametchi, Mimitchi, Kuchipatchi, Meowtchi, Furawatchi, Potsunentchi, Gozarutchi and Sharktchi" width="720">

</div>

A fan-made companion site for **Tamagotchi Paradise**. Plan which Tama you raise, work out what yours will grow into, preview the babies two Tamas can have, and keep family trees of your Tamas.

It is a single static page: no build step, no server code, no accounts. Family trees and settings are saved in your browser.

<p align="center">
  <img src="images/shells/pink_land.png" alt="Pink Land" width="56">
  <img src="images/shells/blue_water.png" alt="Blue Water" width="56">
  <img src="images/shells/purple_sky.png" alt="Purple Sky" width="56">
  <img src="images/shells/jade_forest.png" alt="Jade Forest" width="56">
  <img src="images/shells/orange_tropics.png" alt="Orange Tropics" width="56">
  <img src="images/shells/white_glacier.png" alt="White Glacier" width="56">
  <img src="images/shells/neon_planets.png" alt="Neon Planets" width="56">
  <br>
  <sub>Works with every Paradise version.</sub>
</p>

## Features

### 🧮 Calculator
Already raising a Tama? Copy what your device shows and see where it is headed.
- Pick your Paradise version (shell) and the field your Baby lives in.
- Enter your Tama Cells for the current stage: food cells (Kid), max care and care mistakes (Kid and Young), and connections for the secret Tama (Young).
- See the current Tama, what it grows into next, and the whole line from Baby to Adult.
- Download the previewed Tama's sprite as a PNG.
- Add the resulting Adult to a family tree.

<p align="center"><img src="docs/screenshots/calculator.png" alt="Calculator tab" width="800"></p>

### 📈 Step-by-Step
Know which Adult you want? Pick it, choose one of its paths, and get a stage-by-stage guide: the field, the foods to feed, and the care needed at each stage. The ⬇ button on the preview downloads the Tama's sprite as a PNG.

<p align="center"><img src="docs/screenshots/step-by-step.png" alt="Step-by-Step tab" width="800"></p>

### 🧬 Gene Mixer
Pick two parents (with optional eye and color overrides for parents that were bred themselves) and press **Mix Genes!** to see every possible baby. Each baby takes its eyes from one parent and its color from one parent. Any baby can be sent to the Step-by-Step or Calculator tab.

<p align="center"><img src="docs/screenshots/gene-mixer.png" alt="Gene Mixer tab" width="800"></p>

### 🌳 Family Tree
Keep a record of your Tamas and how they are related.
- Several trees, each with an optional shell that sets its background.
- Branches (columns) and rows, where each row is a generation: partners share a row, and a child sits on the row right under its parents.
- Pair Tamas, link children, move Tamas between rows and branches (linked Tamas move together), duplicate and unlink.
- Export a tree as a JSON file and import it again, as a backup or to move it to another device.
- Save a tree as a PNG picture, with its name at the top and its shell's background, to share it.

<p align="center"><img src="docs/screenshots/family-tree.png" alt="Family Tree tab" width="800"></p>

### ✨ And more
A sound toggle with sound effects recreated from a real device, a ❓ Help menu explaining each tab, and a layout that works on phones.

<table align="center">
  <tr>
    <td align="center"><img src="docs/screenshots/help.png" alt="Help menu" width="420"><br><sub>Help menu</sub></td>
    <td align="center"><img src="docs/screenshots/phone.png" alt="Paradise Planner on a phone" width="250"><br><sub>On a phone</sub></td>
  </tr>
</table>

## Running it locally

The page loads `tama_defs.json` with `fetch`, so it has to be served over HTTP. Opening `index.html` directly from disk will not load the data.

Any static file server works. With Python:

```powershell
py -m http.server 8123
```

Then open <http://localhost:8123>.

## Project layout

| Path | What it is |
| --- | --- |
| `index.html` | The whole app: markup, styles and scripts |
| `tama_defs.json` | Data for every Tama (see below) |
| `images/tamas/<id>/` | Each Tama's sprite in layers |
| `images/fields/` | Field backgrounds (`default.png` for no field) |
| `images/shells/` | Paradise version (shell) icons |
| `images/cell/` | The Tama Cell picture and its food and care icons |
| `images/loading.gif` | Shown while a Tama's sprite is being put together |
| `images/foods/` | Food icons |
| `sounds/` | Sound effects |
| `docs/` | README banner and screenshots |

## Data format

`tama_defs.json` maps each Tama id to:

```json
"mametchi": {
    "name": "Mametchi",
    "stage": 3,
    "color": "light_yellow",
    "offsets": { "x": 0, "y": 6 },
    "data": {
      "breedable": true,
      "secret": false,
      "lab_only": false,
      "path": {
        "land": {
          "display": "Land Field",
          "0": {
            "tama": "babymarutchi",
            "method": {
              "field": 0
            }
          },
          "1": {
            "tama": "land_kid",
            "method": {
              "food": 1
            }
          },
          "2": {
            "tama": "toddle_young",
            "method": {
              "mistakes": 0
            }
          }
        },
        "tamagotchi": {
          "display": "Tamagotchi Planet",
          "0": {
            "tama": "babymarutchi",
            "method": {
              "field": 8
            }
          },
          "1": {
            "tama": "marutchi",
            "method": {
              "food": 3
            }
          },
          "2": {
            "tama": "tama_young",
            "method": {
              "mistakes": 0
            }
          }
        }
      }
    }
  }
```

- `stage`: 0 Baby, 1 Kid, 2 Young, 3 Adult. Raisable Adults are stage 3 with at least one path.
- `color`: the Tama's body color, one of the 16 keys in `COLOR_RAMPS` in `index.html`.
- `offsets`: nudges the eyes layer so borrowed eyes line up on this body. Measured in preview pixels, which are 2 per sprite pixel (so `6` moves the eyes 3 sprite pixels).
- `data.path`: one entry per way to raise the Tama. Steps `"0"`, `"1"` and `"2"` are the Baby, Kid and Young stages, and each `method` says what that stage needs:
  - `field`: the field index (0 Land, 1 Water, 2 Sky, 3 Forest, 4 Tropical, 5 Ice, 6 Cosmic Planet, 7 New Tamagotchi Planet, 8 Tamagotchi Planet).
  - `food`: the diet index within that field's foods, or `"any"`.
  - `mistakes`: the Young-stage care level (0 = no mistakes with max Fullness and Happiness, 1 = 0-1 mistakes, 2 = 2-5, 3 = 6 or more).
  - `connect`: for secret Tamas, how many different Paradise versions to connect with.
- Secret Tamas also have `data.version`, the Paradise version they belong to.

### Sprites

Each Tama folder holds four 65×65 layers, drawn in this order:

1. `color.png`: the body, in grays that the app recolors. Gray 128 is the color's main tone; each step of 24 lighter or darker picks the next lighter or darker shade of that color's ramp (152 is one shade lighter, 104 one shade darker).
2. `base.png`: everything that keeps its own colors (outlines, features, accessories). Leave the body pixels transparent here so the color layer shows through.
3. `eyes.png`: the eyes, which can come from another Tama.
4. `face.png`: anything drawn over the eyes.

The app stacks these layers in the browser into one 65×65 picture for each Tama (and each Tama Cell), then scales it up with sharp pixels wherever it is shown.

To add a Tama, add its entry to `tama_defs.json` and a folder with these four files under `images/tamas/`.

## Credits

- Character, evolution and item information comes from the [Tamagotchi Wiki](https://tamagotchi.fandom.com/).
- The [Tamagotchi Paradise sprite sheets on The Spriters Resource](https://www.spriters-resource.com/lcd_handhelds/tamagotchiparadise/) gave a better view of the Tamas while making their sprites.
- Tamagotchi and Tamagotchi Paradise are trademarks of Bandai. This is an unofficial fan project and is not affiliated with or endorsed by Bandai.
