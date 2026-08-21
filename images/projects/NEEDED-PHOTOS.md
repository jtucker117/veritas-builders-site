# Needed Photos — Midjourney prompts + filing

All project tiles crop to **4:3** (`object-fit: cover`). Generate landscape, save
as **.jpg**, target **under 500 KB**, drop in `images/projects/` using the exact
filename listed.

Prompts below are written for **Midjourney V8.2**. The previous prose versions
(written for a natural-language generator) are in git history if you need them —
`git log -- images/projects/NEEDED-PHOTOS.md`.

---

## READ THIS FIRST

### Midjourney syntax — the things that break

- **`--raw`, not `--style raw`.** V7 used `--style raw`; the V8 family renamed it.
  A carried-over `--style raw` is the single most common V8 migration error.
- **Negatives go in `--no`, never in the prompt body.** MJ has no prose negation.
  Writing "no people, no text" *raises* the weight of people and text — it's a
  reliable way to summon exactly what you're excluding. This was the biggest
  problem with the old prompts.
- **`--ar 3:2`, not "landscape orientation" in words.** MJ honors aspect ratio
  strictly. The old note about the model ignoring dimensions doesn't apply here.
- **`--s 60`.** Stylize controls how hard MJ pushes its own aesthetic. Default is
  100; for photoreal, 50–150. High stylize is what makes images look glossy and
  fake. Low is the single strongest realism lever after `--raw`.
- **Front-load the subject.** MJ weights early tokens most heavily and drops
  detail from the tail of long prompts. Subject first, mundane details second,
  camera/style last.

### Making it feel real, not like stock

Stock photography has a specific set of tells. Avoiding them is most of the work:

| Stock tell | Do this instead |
|---|---|
| Eye contact, smiling at camera | Turned away, absorbed in the work |
| Posed — arms crossed, thumbs up, pointing at plans | Mid-action, caught between movements |
| Brand-new clean PPE and pressed clothes | Faded hi-vis, sweat-stained shirt, dusty boots, scuffed hard hat |
| Perfectly centered, symmetrical | Off-center, subject pushed to one side |
| Clean empty background | Real clutter — cooler, water bottles, extension cords, truck tailgate |
| Golden hour, dramatic light | Flat overcast, or harsh midday with real hard shadows |
| Tack sharp everywhere | Slight motion blur, slightly soft, sensor noise |

Words that pull *toward* stock and should never appear: *professional,
successful, team, confident, dynamic, cheerful, businessman, high-end, luxury,
premium, pristine.*

Words that pull *away* from it: *candid grab shot, snapshot, unposed, ordinary,
worn, dusty, mundane, quick phone photo, slightly awkward framing.*

### People without faces

You want people in frame — they make a jobsite look alive — but no identifiable
faces. Composition does this better than `--no face` does. `--no face, portrait`
is in the universal suffix as a backstop, but the prompt body has to actually
describe a face-free framing or MJ will fight you:

- **Seen from behind** — the workhorse. "a worker seen from behind, facing the
  trench"
- **Head down at the work** — "head down, face hidden under the brim of a scuffed
  hard hat"
- **Cropped by the frame** — "figure cropped at the shoulders by the top edge"
- **Hands only** — "weathered hands holding a tape measure" — strong, intimate,
  reads as real
- **Distant / small in frame** — "two small distant figures across the pad"
- **From above** — "seen from overhead, only the top of a hard hat visible"
- **Motion blurred** — "a blurred figure walking past the foreground"

If a face still renders: regenerate with the figure further away, turned further
from camera, or partially occluded by equipment in the foreground.

### Universal suffix

Paste at the end of every prompt:

```
candid unposed grab shot on an iPhone 15 Pro, flat even available light,
ordinary mid-range finishes, real-world wear and clutter, slightly off-center
framing --raw --s 60 --ar 3:2 --v 8.2 --no cgi, 3d render, illustration,
painting, text, watermark, signature, logo, brand name, face, portrait, eye
contact, smiling, posed, glossy plastic, hdr halo, glowing highlights,
oversaturation, perfect symmetry, stock photo
```

Shorthand below: **`[SUFFIX]`** means paste that block.

---

## GROUP A — Replaces the live "Photo coming soon" tiles

### A1 — `kitchen-custom-cabinetry.jpg`
Fills: `kitchen-remodel.html:161` — "Custom Cabinetry Remodel"

```
a remodeled kitchen in an ordinary suburban Texas home, painted greige shaker
cabinets to the ceiling, quartz counter with light veining, stainless range and
microwave, light oak laminate floor, a paper towel roll and coffee maker on the
counter, a dish towel over the oven handle, a phone charger cable plugged into
the backsplash outlet, eye level from the dining side, flat daylight from a left
window slightly blown out [SUFFIX]
```

*People variant* — swap the last clause for:
```
…a person's forearm and hand at the frame edge wiping the counter with a rag,
cropped at the elbow, motion blurred
```

### A2 — `bathroom-tub-to-shower.jpg`
Fills: `bathroom-remodel.html:162` — "Tub-to-Shower Conversion"

```
a converted walk-in shower in a normal suburban bathroom, frameless clear glass,
white subway tile to the ceiling, a tiled niche with an ordinary bottle of
shampoo, matte black fixtures, linear drain, small bench, a bath mat slightly
askew on the floor, a towel on a hook, water spots on the glass, compact room,
flat ordinary bathroom lighting [SUFFIX]
```

### A3 — `bathroom-guest-refresh.jpg`
Fills: `bathroom-remodel.html:170` — "Guest Bath Refresh"

```
a refreshed guest bathroom in a suburban Texas home, single stained oak vanity,
quartz top with undermount sink, large rectangular framed mirror, one sconce
above, chrome faucet, patterned matte floor tile, a hand towel hung slightly
crooked, a small soap dispenser, a light switch and outlet on the wall, small
room, flat even light [SUFFIX]
```

---

## GROUP B — Service pages that currently have zero photos

Each page needs a 3-tile gallery. Where an image already exists in this folder,
reuse it — only the NEW files below need generating.

### home-additions.html
Reuse: `houston-home-addition-cost-2026.jpg`, `houston-home-addition-cost-2026-recent-room-addition.jpg`

**B1 — `home-addition-master-suite.jpg`**
```
a newly finished primary bedroom addition on an ordinary Texas home, vaulted
ceiling with painted beams, two windows facing a plain green backyard, oak
floors, neutral walls, a doorway into the bathroom, mostly empty — a bed, two
nightstands, a lamp, a stray cardboard moving box in the corner, a roll of
painter's tape on the floor, flat overcast daylight through the windows [SUFFIX]
```

### roofing.html
Reuse: `signs-you-need-a-new-roof-in-texas.jpg`, `signs-you-need-a-new-roof-in-texas-hail-damage-close-up.jpg`

**B2 — `roofing-full-replacement.jpg`** — *good candidate for people*
```
an ordinary suburban Texas house mid roof replacement, new charcoal
architectural shingles over two thirds of the roof, synthetic underlayment and
new drip edge on the rest, two roofers seen from behind kneeling on the slope
with their backs to camera, faded hi-vis shirts, one reaching for a bundle, an
extension ladder against the gutter, opened shingle bundles on the roof, debris
and a tarp on the lawn, a work truck at the curb, plain hazy sky, flat midday
light, shot from the front yard at an angle [SUFFIX]
```

### land-clearing.html
Reuse: `cost-of-land-clearing-in-texas-2026.jpg`

**B3 — `land-clearing-mulching-in-progress.jpg`**
```
forestry mulching in progress on a Texas acreage lot, a tracked skid steer with
a mulching head chewing through underbrush and small cedars, an operator barely
visible behind the scratched cab glass with glare across it, a mulched strip
behind the machine, thick brush still ahead, dust hanging in the air, mud caked
on the tracks, mature oaks left standing, flat late afternoon light, plain sky
[SUFFIX]
```

**B4 — `land-clearing-finished-pad.jpg`**
```
a freshly cleared and graded rural Texas homesite, flat compacted dirt pad,
brush and stumps gone, a ragged line of preserved oaks around the edge, a gravel
drive coming in from the road, survey stakes with faded pink flagging, deep tire
ruts in the dirt, a single distant figure walking the far edge of the pad small
in frame, plain overcast sky, flat light, slightly elevated angle [SUFFIX]
```

### site-work-grading.html
Reuse: `site-grading-vs-excavation-explained.jpg`

**B5 — `site-work-grading-motor-grader.jpg`**
```
a motor grader cutting a slope across a large dirt pad on a Texas commercial
site, a windrow of soil along the blade, a GPS mast on the machine, string lines
and grade stakes in the foreground, a roller compactor working in the
background, a grade checker seen from behind holding a rod at the left edge of
the frame, dust and tire tracks everywhere, flat overcast bright daylight
[SUFFIX]
```

**B6 — `site-work-grading-detention-pond.jpg`**
```
a newly dug stormwater detention pond on a Texas commercial site, graded earthen
side slopes, a plain concrete outfall structure, rock rip rap apron, orange silt
fence around the perimeter, an excavator parked at the top, muddy water pooled
at the bottom, a worker at the pond rim seen from behind looking down into it,
scuffed hard hat, plain sky, flat daylight, shot from the rim [SUFFIX]
```

### commercial-site-development.html
Reuse: `what-commercial-site-development-includes.jpg`, `commercial-site-development-process-overview.jpg`

**B7 — `commercial-site-development-paving.jpg`** — *good candidate for people*
```
a commercial parking lot under construction in Texas, freshly poured concrete
sections with control joints on one side, compacted tan subgrade on the other,
formed curb and gutter, storm inlets set in place, three concrete finishers bent
over the slab with their backs to camera working a bull float, faded hi-vis and
rubber boots, a plain building shell in the background, mud tracked across the
pavement, a cooler and water bottles on the curb, flat daylight, low angle
[SUFFIX]
```

### civil-utilities.html
Reuse: `civil-site-work-checklist-commercial-projects.jpg` (loosely related — or generate all three)

**B8 — `civil-utilities-sanitary-sewer-trench.jpg`** — *good candidate for people*
```
a sanitary sewer installation on a Texas commercial site, an open trench with a
steel trench box, green PVC pipe on gravel bedding, a spoil pile alongside, an
excavator at the trench edge, orange safety fence, two workers standing at the
trench edge seen from above looking down into the hole so only the tops of their
scuffed hard hats and shoulders show, muddy mess around the hole, flat daylight,
plain sky [SUFFIX]
```

**B9 — `civil-utilities-waterline-fire-hydrant.jpg`**
```
a newly set commercial waterline connection in Texas, a yellow fire hydrant on a
concrete thrust block, blue PVC pipe and a gate valve in a half backfilled
trench, tracer wire, a valve box, compacted gravel around it, dirt clods and
tire tracks, a pair of weathered gloved hands at the frame edge tightening a
valve nut with a wrench cropped at the wrist, plain overcast sky, flat light
[SUFFIX]
```

**B10 — `civil-utilities-storm-drain-inlet.jpg`** — *good candidate for people*
```
a storm drainage install on a Texas commercial site, a precast concrete curb
inlet set in place, large RCP storm pipe staged and partly laid in an open
trench, a backhoe positioning a pipe section, a worker seen from behind with
both hands on the pipe guiding it down, faded hi-vis and a scuffed hard hat,
graded dirt and orange silt fence behind, mud and tracks in the foreground, flat
daylight, plain sky [SUFFIX]
```

---

## If it still looks fake

In order of effect:

1. **Drop stylize further** — `--s 25` or `--s 0`. Blunt but effective.
2. **Add one mundane object** that no stock photographer would frame — a garden
   hose, a light switch, a porta-john at the lot edge, a Gatorade bottle in the
   dirt, tire tracks through a puddle.
3. **Degrade the capture** — add `slightly soft focus, mild sensor noise,
   compressed jpeg, shot quickly while walking`.
4. **Break the framing** — add `slightly crooked horizon, foreground partially
   blocked by a truck bed`.
5. **Name the weather** — `overcast humid Texas afternoon, flat gray sky`. Hazy
   flat light is far harder to fake convincingly than golden hour, so MJ leans
   less on its glossy defaults.

If a face renders despite `--no face`: push the figure further from camera, turn
them further away, or occlude them with foreground equipment. Don't add more
negatives — that isn't where the leverage is.

---

## Disclosure — these are Example Scopes

Every image generated from this file is a **generated example scope, not a
photograph of completed Veritas work**. On the service pages that's carried by
the `Example Scope` tag plus the section lead. If any of these images are used on
social, they additionally need a burned-in corner label and a first-line caption
disclosure — see `.pipeline/social-posts.md` → "AI imagery rules." A social image
travels without its page context, so the page-level tag doesn't come with it.

Never use these for a before/after, a testimonial pairing, or anything captioned
as a finished Veritas job.

---

## Filing checklist

1. Save each generated image as **.jpg**, landscape (3:2 or 4:3 — tiles crop to
   4:3). V8.1+ renders 2K natively, so no upscale step is needed.
2. Compress to **under 500 KB** (Preview → Export → Quality ~70, or `sips`).
3. Drop into `images/projects/` with the **exact filename** above.
4. Wiring into the page (Claude handles this):
   - **Group A:** replace the `<article class="project placeholder">` block with a
     real `<article class="project">` block (copy the working example above it in
     the same file) and delete the `<div class="project-photo" role="img" ...>`.
   - **Group B:** these pages have no gallery yet — a new
     `<section class="section" id="work">` block gets added, modeled on
     `kitchen-remodel.html`.
5. Real descriptive `alt` text (location + scope + finishes), matching the
   existing tiles — it's doing SEO work on these pages.
