# TikTok video pipeline (Linen & Form)

Vertical 1080x1920 product videos built from the real Amazon listing photos. Three layouts in `gen3.py`:
- `spot`: one product, full-bleed photos, hook text + feature pills, end card
- `list`: numbered roundup on a solid color (pal = background, text, accent)
- `check`: notes-app checklist with a photo for each item

`videos.py` holds the video specs (dict `V`), `captions.json` the TikTok captions (every caption ends with `#ad As an Amazon Associate I earn from qualifying purchases.`).
`products.txt`: `ASIN price KEY imageIds` (image IDs from the listing's hiRes images). Download with
`curl -o img/KEY_i.jpg https://m.media-amazon.com/images/I/<id>._AC_SL1500_.jpg` (escape `+` as `%2B`).

Run: `TT_DIR=/path/to/workdir/ python3 videos.py <name> [preview seconds,comma,separated]`. Preview first, look at the frames, then render.
Fonts: Cormorant Garamond + Jost variable TTFs (paths at top of gen3.py).

Rules that matter:
- End cards point to Pinterest ("Shop it on Pinterest: Linen & Form"): the TikTok has no bio link (needs 1,000 followers or a business account).
- Crop away the brand's text overlays on listing photos with `z` (zoom) + `fx`/`fy` (focus 0-1).
- Only claims that are on the listing. Prices as "Under $X" from the current price.
- Upload via Buffer (channel linenandform0) from a path under the repo, one per day at 12:00 PM PT. Free plan: 10 queued posts max.

## Batch log
- 2026-11-02: 01-moffe-lamp … 10-small-space (public/videos/tt/), queued in Buffer for Nov 3–12, 12:00 PM PT (04 re-encoded at crf 25 to stay under the 10 MB upload limit).
- 2026-11-10: 11-blackout-curtains (spot, Joydeco), 12-fall-evening (list), 13-guest-room (check), 14-sofa-throw (spot, RYXTHALA), 15-hosting (list), 16-evening-lighting (check), 17-entry-rug (spot, WondRg), queued for Nov 12–18, 12:00 PM PT, AI toggle off. 10-small-space was not in the queue for Nov 12 (likely never queued); the Oct 18 "Cozy fall bedroom refresh" post is stuck in the queue with an error and takes one of the 10 free slots. Prices checked on Amazon 2026-11-10 (Joydeco now $27.99, floor lamp $33.99, waffle $23.99, ribbed lamp $39.99).
- 2026-11-16: 18-gift-guide (list, espresso/gold), 19-winter-bedroom (check), 20-wood-lamp (spot, MOFFE), 21-under-40 (list, clay), 22-calm-living-room (check), 23-jar-lamp (spot, Nourison), queued for Nov 19–24, 12:00 PM PT, AI toggle off. Queue now 10/10 (incl. the stuck Oct 18 error post). Prices checked 2026-11-16 (Joydeco $30.59, sconces $34.99, waffle $29.99, floor lamp $29.97, MOFFE $79.99, jar lamp $89.99). Joydeco campaign ended Nov 15. MOFFE_3 has brand text over most of the frame; crop MOFFE_0 at z=1.7, fy=1.0 for a base close-up instead.
- 2026-11-23: 24-guests-tomorrow (list, sand/clay), 25-sofa-weekend (check), 26-travertine-tray (spot), 27-hotel-bedroom (list, olive/clay), 28-entryway (check), 29-waffle-throw (spot), 30-gifts-under-40 (list, cream/olive), queued for Nov 25–Dec 1, 12:00 PM PT, AI toggle off. Queue now 10/10 (incl. the stuck Oct 18 error post). No new products this batch. Prices checked 2026-11-23 and updated in products.txt (MOFFE $84.99, throw $31.99, WondRg 2x3 $7.99, 8x10 $84.99, tray $45.99, waffle $20.51, jar lamp $76.48, duvet $56.51; Joydeco $23.76 with 1 left in stock, skipped). In the time list, find the "12:00 PM" option and scroll_to + click it; Dec 1 can be clicked directly in the November grid.
- Buffer time field: typing into it doesn't replace the value; open it and click the "12:00 PM" option in the suggestion list instead.
- Buffer upload limit through the Chrome tool: 10 MB per file; re-encode with `-crf 25` if bigger.
- 2026-11-30: 31-shelf-styling (check), 32-linen-pillows (spot, new Foindtower pillow covers), 33-december-living-room (list, sand/olive), 34-party-ready (check), 35-vase-trio (spot, new vase set), 36-winter-nights (list, espresso/sand), 37-styled-bed (check), 38-knit-throw (spot, RYXTHALA), queued for Dec 2–9, 12:00 PM PT, AI toggle off. Queue now 10/10 (incl. the stuck Oct 18 error post). New products: PILLOW B0CKRBWK64 (Foindtower linen-look covers, 70% ramie/30% cotton, set of 2, 18x18, covers only, $18.99) pinned to Neutral Living Room; VASE B0DXBR8TYV (whitewashed vase set of 3, waterproof inside, $26.99) pinned to Expensive-Looking Home Finds. Prices checked 2026-11-30 (MOFFE $79.99, Joydeco $26.39 with 5 left, board $29.98; others unchanged). THROW_2 has "60 in" brand text; use THROW_3 at z=1.9 for a texture close-up. VASE_2 crops the vase; use VASE_7. Buffer now shows a "Posts left on the Free plan" banner at the top that pushes New Post down to y≈132 (the banner's "Start trial" button sits where New Post used to be).
