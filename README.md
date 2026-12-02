<p align="center"><img src="art/social-preview.png" alt="Letopis"></p>

<h1 align="center">Letopis</h1>

<p align="center"><i>An idle civilization that lives on its own server. You just watch it grow.</i></p>

<p align="center">
  <a href="art/screenshot.png"><img src="art/screenshot.png" alt="A Stone Age world in Letopis" width="32%"></a>
  <a href="art/screenshot-2.png"><img src="art/screenshot-2.png" alt="Walled villages of the New Stone Age" width="32%"></a>
  <a href="art/screenshot-3.png"><img src="art/screenshot-3.png" alt="An Iron Age town by the sea" width="32%"></a>
</p>

Letopis (Bulgarian for *chronicle*) is a self-hosted idle simulation of a whole human history.
A handful of families start in the Stone Age and, with nobody pressing a button, discover fire, farming, writing,
kingdoms, steam engines, computers and finally rockets to Mars. You don't play it, you **watch it live**:
open the page over breakfast, on the TV in the evening or on your phone, and see how far your people got.
The world keeps living on your server while nobody is looking.

<p align="center">
  <a href="#get-it-running"><b>Get it running in one minute</b></a> ·
  <a href="https://github.com/leppermesiah/letopis/releases/latest"><b>Android app (APK)</b></a> ·
  <a href="https://github.com/leppermesiah/unraid-templates"><b>Unraid template</b></a>
</p>

## What you'll see

**A world that grows by itself.** A generated land of rivers, forests, mountains, coasts and islands, drawn in a cozy
isometric pixel-art style. Seasons come and go, snow falls in winter, water ripples and rivers run downhill.
When the first ships reach the edge of the map, a new map opens beside it, up to a world of 5×5 maps.

**Real people, not numbers.** Every person has a name, parents, children, a partner and inherited traits.
Clans wander, split, trade, learn from each other, settle into villages and grow into walled towns and modern cities.
Click anyone to read their life story and family tree back to the very first humans.

**Nine ages of history.** Stone Age, New Stone Age, Bronze, Iron, Middle Ages, Early Modern, Industrial,
Information and Space Age, with over 100 discoveries that arrive close to their real dates. The look changes with them:
huts become castles and skyscrapers, canoes become galleons, roads get railways, trains, cars and planes.

**History's famous faces.** 385 real people, from Imhotep to Steve Jobs, are born into your world in the year they
were born. They make their own discoveries and die the way they really did. A red star marks them on the map.

**Kingdoms and wars without violence.** Towns join kingdoms, crowns pass from father to son, borders shift,
and the chronicle tells the story.

**Mars.** In the Space Age the first rocket takes families to Mars, where a second world grows under glass domes.

**A living chronicle.** Every birth of note, discovery, founding, famine and voyage goes into the chronicle,
with clickable people and places. "While you were away" shows the highlights since your last visit.

**Made for the whole family.** Kids mode with bigger letters and simpler stories, 100 tiny fairy-tale secrets hidden
around every world, and a tour mode where the camera wanders by itself and stops where something happens. Lovely on a TV.

**In three languages.** Bulgarian, English and German, switchable at any time. People, clans and towns get names
native to each language, and big towns take the names of real cities when their time comes.

**Charts and real numbers.** Population, villages, kingdoms and discoveries over time, and a "Real numbers" view
that shows how many people lived on the real Earth in that year.

**Safe and sound.** The world is saved every 2 minutes, a daily backup is kept, and you can take the world back
to any earlier day from the menu.

## Pace

About three months of real time take the world from the Stone Age to the present day; after that it keeps going.
The Stone Age is the fastest (a year in about 3 minutes), the modern centuries the slowest (a year in about 1.5 hours).
Each discovery has a target date, and its chance rises or falls when the world runs ahead of or behind history.
So the world always feels alive, but there is always something new tomorrow.

## Get it running

### Docker

```sh
docker run -d --name letopis -p 2222:2222 -v /path/to/letopis-data:/data --restart unless-stopped ghcr.io/leppermesiah/letopis:latest
```

Then open `http://<host>:2222/`. That's it, your world has begun.

### Unraid

Install **Letopis** from the **Apps** tab (Community Applications). The template lives in
[leppermesiah/unraid-templates](https://github.com/leppermesiah/unraid-templates). To add it by hand instead:

- Repository: `ghcr.io/leppermesiah/letopis:latest`
- Port: `2222` → `2222`
- Path: `/data` → `/mnt/user/appdata/letopis`

### Android app

Download the APK from the [latest release](https://github.com/leppermesiah/letopis/releases/latest).
The app shows the game from your own server in full screen and, about every 15 minutes, even when it is closed,
sends notifications about the big events you choose: discoveries, famous births, new kingdoms and more.
On the first start it asks for the server address (for example `192.168.1.10:2222`), and it can keep several servers.

### Home Assistant

The page works nicely in a Home Assistant webpage card, and `/api/health` makes a handy sensor
(year and population) for Home Assistant or any uptime monitor.

### Saving and backups

The world is saved every 2 minutes and when the container stops, and continues where it left off after a restart.
A snapshot is kept every day (the last 7 days, 4 weeks and 12 months); pick one under **☰ → Backups** to take the world
back to that day. If humanity dies out, the world is archived in `/data/archive/` and a new one begins a minute later.

### Settings (environment)

| Variable | Default | Meaning |
|---|---|---|
| `LETOPIS_PORT` | `2222` | web port |
| `LETOPIS_DATA` | `/data` | where the world, the chronicle (SQLite), the backups and the archive live |
| `LETOPIS_SPEED` | `1` | time multiplier, only for testing |
| `LETOPIS_SEED` | random | seed of the first world |
| `TZ` | `Europe/Sofia` | time zone |

## Building from source

Requires Node.js 22.

```sh
npm ci
npm run dev     # runs at x200 speed with data in ./data, http://localhost:2222
npm run build   # production build into dist/
```

### Graphics

The sprite sheets live in `art/sheets/`.
After changing or adding a sheet (needs Python, Pillow and NumPy):

```sh
python3 -I tools/slice_sprites.py   # cuts the sheets into single sprites in art/cut/ and cleans the halos
python3 -I tools/build_atlas.py     # builds public/sprites/atlas*.webp and atlas.json
```

The finished atlas is in git, so Python is not needed to build the game.

### Android

Needs JDK 17, Gradle 8.10 and the Android SDK: `gradle -p android assembleRelease`.

## API

`/api/health`, `/api/world`, `/api/snapshot`, `/api/chronicle?before=&after=&min=&limit=`, `/api/since?after=`,
`/api/news?after=&kinds=&lang=&kids=` (the Android notifications),
`/api/person/:id`, `/api/tree/:id`, `/api/band/:id`, `/api/heroes`, `/api/famous`, `/api/discoveries`, `/api/stats`, `/api/worlds`,
`/api/backups`, WebSocket `/ws`. The same under `/mars/...` for the second world.

## Credits

Everything taken from outside, with its author and license, is listed in [CREDITS.md](CREDITS.md).

## License

[MIT](LICENSE). The third-party libraries keep their own licenses, listed in [CREDITS.md](CREDITS.md).
