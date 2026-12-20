---
title: CLAUDE
source: micrograinfilms/particle-empire
author: Paulie Lebel and Claude
published:
created: 2026-12-18
description: "How the Particle Empire portfolio site is built and how work runs in this repository: branches, the console look design system, technical rules and open items"
tags:
  - Cinematography
  - AI
  - Particle_Empire
aliases:
  - particle empire repo rules
  - portfolio site rules
  - console look design system
type: Reference
---

# Working in this repository

This is **Particle Empire**, the portfolio site of Paul Normand Lebel (spelled Normand, never Norman). One single page brings together his three disciplines: cinematography (his film business is Micro Grain Films), street photography, and sound design. It replaces three older sites: aboxinthesea.com, micrograinfilms.com and paulnormandlebel.com. Micro Grain Films stays the business name for contracts and invoices but is not the front facing brand. "A Box in the Sea" stays as the name of the sound to plotter drawing body of work.

Paulie is the creative director and makes every design decision. Claude writes the code. Paulie is a self taught artist and a beginner coder: explain things in plain conversational prose, from first principles, and give one recommendation at a time.

This repository is the source of truth and the backup. A decision or asset that matters goes in here, in the same session that produced it.

## Where things go

| Path | Holds |
|---|---|
| `index.html` | the whole site in one file: HTML, CSS and JavaScript, with the film stills embedded as base64 and the pixel animations embedded as brightness data |
| `versions/` | frozen copies of the downloaded checkpoints this repository started from; never edit them |
| `lab/` | test pages kept apart from the site; `lab/accretion.html` is the Accretion organism from `touchdesigner-visuals` rebuilt in WebGL, in gold, with no sound yet (open it, or add `?bench` to time frames; `?embed` hides the panel for use inside a page). `lab/home.html` is a copy of the live home with Accretion in the center screen, a short note with text links in place of the title and cards, and two mode panels: AUTO (it grows by itself) and TERRAFORM (a frame at the center; 1 key thin slices, 2 a ridge, 3 a mass, 4 carves; any key switches to it); a mockup, `index.html` is unchanged. Serve the folder (`python3 -m http.server 8765 --bind 127.0.0.1`) to view them |
| `README.md` | a short public description of the branches |
| `CLAUDE.md` | this file |

`index.html` is about 1.2 MB because of the embedded images and frame data. Never print it whole or read it top to bottom. Find things with `grep -n` and read line ranges. Make edits as targeted replacements, and never retype embedded data from tool output, which can be cut short.

## Branches

| Branch | What it is |
|---|---|
| `main` | the live version of the site; it started as `particle_empire_v1.html` from Aug 18, 2026, in the original orange amber |
| `console-look` | the redesign in progress, described in [[#The console look]]; work happens here unless Paulie says otherwise |
| `saved/particle-empire-v1` | a frozen copy of the original site; never move or delete it |
| `saved/console-amber` | the first console look pass, still orange, kept for comparison; never move or delete it |
| `saved/console-gold-home` | the gold home screen with bigger panels, before the detail views were restyled; never move or delete it |

Branches named `saved/` are fixed restore points. Before a change Paulie may want to come back from, make a new `saved/` branch at the current commit and push it. Never force push. Pushing git tags from Claude's cloud workspace was refused by GitHub, which is why restore points are branches rather than tags.

If the console look wins, it gets merged into main. If not, main is untouched.

## Viewing the site

Open `index.html` in a browser (`open index.html` in Terminal from this folder). After each change, tell Paulie to reload the page with Command R. The fonts load from Google Fonts, so the page needs an internet connection to show the right type.

## The console look

The `console-look` branch restyles the site after a reference Paulie chose, a screen called Logistics Console: chunky pixel title type, striped title bars, boxed readout tiles, filled primary buttons, all inside a rounded monitor housing.

**Color.** One phosphor color, mustard gold `#FFB000`, sampled from the reference screenshot. Every dimmer tone is that same gold at lower opacity, written as `rgba(255,176,0,x)` and the CSS variables `--a80` down to `--a06`. Highlights are `#FFC53D` (`--amber-hi`) and `#FFDA75` (`--amber-hot`). The screen glass is `#0A0600`, behind the housing is black, and text on gold is `#0D0800` (`--ink`). The variable names still say amber from the orange version; the values are gold. The `main` branch still uses the orange `#E8891E`.

**Type.** Press Start 2P for chunky display: the title, the discipline title bars, the name in the System tile. VT323 for labels, readouts, buttons and body text. IBM Plex Mono is still used inside the detail views, which have not been restyled yet.

**Frame.** A rounded monitor housing (`.housing`) holds the screen (`.screen`). Scanlines and the phosphor glow are the screen's `::before` and `::after`. Across the top is a row of three tiles on every screen: System, the menu, and Status. Along the bottom is a row of dim key chips. The date and Signal tiles were removed to make room for the menu.

**Menu.** HOME / CINEMATOGRAPHY / PHOTOGRAPHY / SOUND / ABOUT, in VT323, as plain words with dim slashes, never boxed one by one. The current page is lit and underlined. It is on every screen so moving between pages never changes the top row, and it is a second way into each discipline besides the home panels.

**Side rails.** Six modules on each side. Their labels are small dim text in the top left of each box, not filled bars.

| Left rail, top to bottom | Right rail, top to bottom |
|---|---|
| Coordinates | Scope |
| Data Stream | Output |
| Light Studies | Alignment |
| Levels | Control |
| Exposure | Data Shapes |
| Waveform | Channels |

**Discipline panels.** Cinematography, Photography and Sound Design sit side by side under the title. Each has a dim striped mustard title bar that turns full gold on hover, gets a double outline on hover, frames its animation in a thin inner screen, and has an outlined ENTER button that fills gold on hover. Clicking a panel opens that discipline's detail view while the frame stays in place. The panel row is 1144 px wide at most, 30 percent bigger than the first pass.

**Buttons.** Outlined by default. A lit or primary button is filled gold with dark text and scanline stripes.

**Title.** PARTICLE EMPIRE is drawn on a canvas in Press Start 2P with a glow and a blinking block cursor after it. Around it is a cloud of 120 twinkling plus signs that spring toward the center, jitter, flash and fade, densest at the center.

**Data Stream.** A canvas grid of about 180 squares, sized to fit its box with the same 9 px margin on all four sides. It talks in patterns: phrases of three to six quick patterns, a pause on the last one, and sometimes a near silent beat before the next phrase. Each new pattern sweeps in from a side, from the center or scattered, and squares flash as they switch on. The patterns include the plus sign, rings, diamonds, a checkerboard, stripes, rising level bars, a sine trace, rows of binary data, a frame, a center glow, a scattered burst, bands and columns.

**Cursor.** A glowing plus sign, blinking every 400 ms over the discipline panels and the nav items.

**Decorations** should feel drawn on the screen, not boxed.

## The animations and detail views

Cinematography's panel is a scanning sensor readout. Photography's is a soft pixelated portrait on the sensor grid. Sound Design's is 40 video frames reduced to an 80 by 58 grid of 4 bit brightness, cross faded and looped back and forth.

**Detail views.** Entering a discipline hides both side rails and the corner marks, so it reads as a different screen; the top row and bottom chips stay. There is no heading above the work. Films and photo series are small screens in the panel style: a striped title bar with the name and a number, the picture in a thin inner frame with scanlines. Two across, with 56 px between columns and 48 px between rows. Each is 85 percent of its width in the original layout with the rails, which keeps the size in proportion on any screen; the side margin works out to 7.5 percent of the center width plus 175 px.

The cinematography view shows four film stills (Otis Williams, Kilimanjaro and Safari for REI, Run Happy for Brooks, The Mentor). They are repeated four times as a placeholder to show a full page; delete the repeat when the real stills arrive. Each has a footer with the client and a ▸ PLAY button. At rest the still is bright and in full color; on hover it darkens under a gold wash and the big glowing VT323 title with the client under it fades in.

The photography view is a two column masonry of street photo series. At rest the photo is bright with the gold bar at the bottom showing the series name, frame count and ▸ ENTER SERIES; on hover the photo darkens, the bar drops away, and the big glowing title with the frame count fades in.

## Technical rules

The site is one file with no frameworks and no build step.

Every animation loop runs through the shared `raf30` helper, which caps drawing at 30 frames a second. Canvases size themselves to the device pixel ratio.

The photography masonry uses explicit `.masonry-col` flex columns, not CSS columns. CSS columns broke scrolling: content flowed sideways and only two cards showed. Mouse wheel scrolling anywhere in the detail view is forwarded to the masonry.

Never stack CINEMATOGRAPHY and PHOTOGRAPHY as large words. Stacked, they read as the same word, which is why the disciplines are side by side panels.

A `.beam` style for a scan beam exists, but no beam is on the page right now. If one comes back, it travels top to bottom only and never reverses, shows for 5 to 10 seconds, disappears for 1 to 2 seconds, and flickers.

## How work runs

One change at a time. Make it, tell Paulie to reload, and wait for his reaction. His feedback is short and directional ("too big", "bring it closer", "reverse it"). When he approves a change, commit it and push it.

A commit message is a plain sentence saying what is now true, in sentence case, with no type prefixes and no dashes.

When an input is missing (a file, an image, a number), say so and wait. Do not rebuild it from other sources and carry on.

Every number is either sourced or marked as derived with its inputs shown. Nothing is estimated and presented as fact.

Anything for Paulie to paste or type goes in its own code block, one command per block.

Every prompt written for Claude Code opens by naming this folder and checking it: cd in, run `pwd` and `git remote -v`, and stop if the remote is not github.com/micrograinfilms/particle-empire. Other repositories sit beside this one in `Claude Code Apps`.

## Open items

The real film stills and titles, about 15, are needed to replace the repeated placeholder films.

The Sound Design and About detail views are placeholders and have not been built.

Home needs a reason to come back to. The idea Paulie liked: make Home playable with his own work, a browser version of one of his TouchDesigner visuals (the terrain in `touchdesigner-visuals`, or the organism) that his own sound clips drive, with the home gauges as the controls. The visual is Accretion. Its browser test is `lab/accretion.html`, which Paulie has approved as it stands: four brushes (three build in amber, one carves in red), any four keys play them, widths swing on slow LFOs with thin strokes building higher, side light, depth of field, faint trails. Paulie is rethinking Home around it, with every gauge measuring or controlling something real.

Next changes Paulie asked for in Terraform (not done yet):
- Carving: only the frame and its center dot turn red. Drop the big red glow on the surface, so you can watch the destruction underneath.
- 1 key (thin slices): a little wider and taller.
- 2 keys (ridge): the width is right; taller.
- 3 keys (mass): looks great, leave it.
- Then try the three cards as see-through windows along the bottom of the center screen.

Ideas Paulie has raised for it, not yet decided or built:
- Two big cards to start: Auto (plays itself with defaults Paulie picks for a spectacular image fast) and Manual (you play it).
- A few of the sliders on screen for visitors to play with, styled as console gauges.
- More hidden controls drifting on their own (roughness and the like), for more variation.
- A pause, and saving a picture as PNG or JPEG.
- Later, a game of sculpting wild shapes and fusing them together.
- Sound: four looping clips, one per brush, held while the key is held. Paulie sends mono 16-bit WAV, 44.1 or 48 kHz, 2 to 8 seconds, cut to loop; the web copies aim at 100 to 150 KB each.

The final domain and URL for the site are not decided.
