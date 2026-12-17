# Image compression: quality, formats and KB targets

## What "quality" actually does

JPEG/WebP quality is not a percentage of size kept — it's a **quantization strength**. Dropping quality from 90 to 70 can halve the file with almost no visible change; dropping below 40 starts destroying edges and text. Rule: test at 75–85 first; go lower only if the target demands it.

## Format choice

| Format | Best for | Watch out |
|---|---|---|
| JPEG | Photos, complex gradients | No transparency; quality < 40 shows ringing |
| WebP | Most web images; usually 25–35% smaller than JPEG at equal visual quality | Old software may not read it (rare in 2026 browsers) |
| PNG | Screenshots, flat art, text, transparency | Lossless — a "compressed" PNG is barely smaller; resize instead |

If the target is "as small as possible without visible loss", **WebP at quality 70–80 beats JPEG almost every time**.

## Hitting an exact KB target

There is no formula — size depends on content. The reliable method is **binary search over quality**:

1. Try quality = midpoint between min and max.
2. Too big? Search the lower half. Fits with room? Try the upper half.
3. ~7–8 probes find the best quality for any target (that's why compressors with "target size" mode take a moment).

Two things tools often get wrong:

- **PNG has no quality knob** — if the target is unreachable in PNG, the only honest option is converting to JPEG/WebP (keep the original PNG if you need the transparency back).
- **A target below the minimum is unreachable.** Every image has a floor: even quality 5 produces *some* size. A good tool reports "unreachable, minimum is X" instead of silently returning junk.

## Checklist before uploading anywhere

- Resize first — a 4000px photo displayed at 800px wastes 95%+ of its bytes.
- Strip EXIF if the photo is going public (GPS coordinates are often inside; see [exif notes](#)).
- Pick WebP when the platform accepts it; JPEG when it doesn't; PNG for screenshots and anything with text.
- Compare "before/after" *visually at 100% zoom* on the worst region (text edges, faces) — not on the thumbnail.
