# Wayback Wireless

An illustrated 1960s story radio built from household junk. Turn the bicycle cog to pick a decade, turn the daisy from calm to wild, and a drawn character tells you a story out loud.

![The suitcase radio tuned to the 1960s](docs/preview.png)

## Run it

Open `index.html` in a browser, or use the launcher (Python 3.7+, nothing to install):

```bash
python main.py              # http://127.0.0.1:8000
python main.py --port 0     # any free port
```

## Controls

| Control | What it does |
|---|---|
| Cog | Changes the station, 1940s to 1990s |
| Daisy | Sets the mood. Wilder means more detours, looser delivery and wavier rings |
| Light switch | Power |
| Tape measure | Jumps straight to a decade |
| Tell me another / Hush | New story / stop talking |

Drag the knobs, or focus one and use the arrow keys.

## Stations

| Decade | Storyteller |
|---|---|
| 1940s | Eleanor, wireless operator in blackout London |
| 1950s | Duke, soda jerk on Route 66 |
| 1960s | Wendy, folk singer at the moon launch |
| 1970s | Rico, disco DJ |
| 1980s | Chip, Miami stockbroker |
| 1990s | Britta, bassist in a garage band |

The people and stories are invented.

## Voices

Speech uses the browser's built-in Web Speech API, so quality depends on the browser and the voices installed. Microsoft Edge usually has the most natural ones. With no voice available, the story is still highlighted line by line. No API key is needed.

## How it works

Everything is in `index.html`: plain HTML, CSS and JavaScript, no build step. The art is SVG drawn in code. The only outside request is for Google Fonts; offline, fallback fonts are used.

To change a station, edit its entry in the `D` array:

| Key | Meaning |
|---|---|
| `prog`, `name` | Programme title and storyteller |
| `a`, `b`, `c`, `z` | Opening, middle, turn and ending. One of each is picked per story |
| `w` | Detours, added as the mood goes up |
| `r`, `pt`, `sex` | Speech rate, pitch and preferred voice |
| `sky`, `sky2`, `land` | Scene colours |
| `who`, `bg` | The character and scene drawings |

## Host it on GitHub Pages

In the repo, go to **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
