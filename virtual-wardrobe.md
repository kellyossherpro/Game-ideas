# Virtual Wardrobe App 👗

> Captured 2026-07-16 — personal idea, weekend project. Not started yet.

## The idea

You add photos of yourself. The app looks at the outfit you're wearing,
figures out where each piece is from (so it can pull a better/cleaner
picture of it), and builds a **virtual wardrobe** of all your clothes.

You can categorize items by:

- **Style** (smart-casual, sporty, formal, streetwear…)
- **Colour**
- **Season** (spring / summer / autumn / winter)
- **Where you could wear it** (work, dinner, gym, holiday…)

The point: no more digging through your closet. Plan your outfit on your
phone.

## Feasibility — is it possible?

Yes, mostly. Broken into pieces, they're not equally easy:

### 1. Detect the outfit from a photo — ✅ very doable
Detecting and segmenting clothing items (top, bottoms, shoes, jacket,
dress) from a photo is a well-solved computer-vision problem. Off-the-shelf
fashion-segmentation and attribute-detection models exist. A multimodal
vision model can describe a garment, its colour, style, and material
well. Realistic today.

### 2. Auto-categorize by style / colour / season / occasion — ✅ very doable, and the best part
This is where AI genuinely shines. Hand a vision model a photo of a garment
and it can tag it: *"navy wool blazer, smart-casual, autumn/winter, good for
work or dinner."* Auto-tagging is the feature that makes the app feel magic
vs. a manual spreadsheet.

### 3. "Find where it's from" — ⚠️ the hard / unreliable part
Reverse-image-searching an outfit to identify the exact brand/product is
possible but unreliable:
- Visual product search exists (Google Lens, Pinterest Lens, retailer APIs),
  but works best on clean product shots — not a mirror selfie where the
  garment is wrinkled, angled, or partly hidden.
- Identifying the exact SKU ("Zara ribbed knit from AW23") is hit-or-miss
  unless the item is distinctive or a logo/label is readable.
- No single clean API reliably says "this jumper is from Uniqlo." You'd
  stitch together visual-search services and accept it's a *suggestion*.

**Recommendation:** treat "find where it's from" as a **nice-to-have
suggestion** ("looks similar to these →"), NOT a core promise. If the app
depends on it, users get frustrated. As a bonus, it feels delightful.

### 4. Virtual wardrobe + outfit planner on phone — ✅ standard app work
Once items are tagged, a browsable/filterable closet and outfit planner is
normal mobile-app development. Good UX, no AI magic required.

## Reality check

- **Not novel** — Whering, Acloset, Save Your Wardrobe, Indyx, Stylebook
  already do a lot of this. That's good news: proven demand + proven
  viability. The edge is doing auto-tagging / outfit suggestions better,
  or nailing a niche.
- **The tedious part is data entry.** Every wardrobe app lives or dies on
  how painful adding clothes is. The "just take a photo, it auto-fills
  everything" instinct is exactly right — that's the differentiator.
- **Weekend MVP scope:** photo → AI auto-tags the garment → saves to a
  filterable closet. Skip "find where it's from" for v1. That alone is a
  usable, satisfying app.

## Rough build sketch (for later)

- Phone app: React Native or Flutter (one codebase, iOS + Android)
- Photo → vision model API for segmentation + attribute tagging
- Store items + tags in a simple backend / database
- Filter/browse UI + outfit-planner screen
- (Later) visual-search integration for the "where's it from" feature

## Open questions / decisions for the weekend

- [ ] iOS-first or cross-platform from day one?
- [ ] Which vision model/API for tagging? (accuracy vs. cost vs. privacy)
- [ ] Is "where it's from" worth building for v1, or park it?
- [ ] How opinionated should outfit *suggestions* be vs. just storage?
- [ ] Privacy: photos of yourself — on-device processing vs. cloud?
