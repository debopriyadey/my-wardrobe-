# My Wardrobe

A single-file, mobile-first personal wardrobe planner, outfit scorer, shopping gap tracker, and trip packing assistant built in vanilla HTML, CSS, and JavaScript ([`My wardrobe.html`](My%20wardrobe.html)).

All state is stored locally in the browser (`localStorage` under `wardrobe-v1`) with no backend, accounts, or build step.

---

## Current Features

The app has 4 tabs (`Outfits`, `Wardrobe`, `Shop`, `Pack`) with a shared readiness progress bar (`pieces owned`, `still to buy`, `% ready`) across the top.

### 1. Outfits (Default Landing Tab)
- **Greeting & daily context:** Displays time-of-day greeting (`Good morning / afternoon / evening`) and `en-IN` date.
- **11 occasions with aliasing:** `WFH`, `Everyday`, `Smart casual`, `Office`, `Date night`, `Dinner`, `Family`, `Evening out`, `Travel`, `Formal`, and `Gym`.
- **Controls:** Auto-detected `Season` filter chips (`Spring`, `Summer`, `Monsoon`, `Autumn`, `Winter`, `All`) and `Add a layer` toggle, displaying up to the **best 3** outfits (with `#1` marked as `Best pick`).
- **Ranked outfit cards (scored 0–10):**
  - Proportional colour-swatch bar across `top`, `bottom`, `shoes`, and optional `layer`.
  - Clash detection (skips `WFH`/`Gym`): blocks same-colour top & bottom (except white/beige/grey), same-colour layer & inner piece (except black/white/grey/beige), hoodie over casual/linen shirts, black + navy, green + olive, red + pink, double denim, and brown shoes with black bottoms.
  - Heuristic scoring based on target formality per occasion, proven pairs, preferred colours (`black`, `white`, `navy`, `olive`, `blue`, `burgundy`), light/dark luminance contrast, boot-trouser colour synergy, and seasonal brightness.
  - Styling tips (tucking, sleeve rolling, collar placement, trouser cuffs) and cross-occasion tags ("Also works for...").
  - **Accessory pairing:** Picks from your Casio watches (`A158`, `Royale`, `F-91W`, `W-218`, `analog-digital rectangle`, `Black G-Shock`), recommends black or brown belt, optional cap, and sunglasses (outside Monsoon).
- **Occasion gaps:** Highlights up to 3 unowned items that unlock outfits for the selected occasion with one-tap `I own this`.
- **Suggestions feed:** Surfaces seasonal advice, top 3 "Buy next" items ranked by priority and compatibility count, colour-balance warnings (4+ pieces in one colour family), missing neutral colours (`beige`, `grey`), occasions with zero outfits yet, and owned tops/bottoms that do not pair with anything.

### 2. Wardrobe (`My wardrobe`)
- **Built-in catalog:** Preloaded wardrobe covering T-shirts, Polos, Casual shirts, Linen shirts, Jeans, Chinos, Trousers, Casual bottoms, Shorts, Outerwear, Knitwear, Footwear, Gym wear, Accessories, and Ethnic wear (kurtas).
- **Search & category filters:** Instant search and category chips with expandable rows showing pairings, suitable occasions, styling notes, and ownership toggles (`I own this` / `Mark as not owned`).
- **Build outfits from any piece:** Choose any piece from the top dropdown (`Choose a piece to style...`) or expand a row and tap `Create outfit` to generate up to 3 scored outfits built around that piece (covering tops, bottoms, shoes, layers, and accessories), complete with occasion chips, a layer toggle, and automatic all-season / shopping-list fallbacks when needed.
- **Custom items:** `Add` dialog (`Name` + `Category`) to add new pieces and `Remove` them later.

### 3. Shop (`Shopping list`)
- **Prioritized buy list:** Separates core `To buy` items from `Optional` items.
- **Filters & sorting:** Search box plus filters for Category, Priority (`Very high` to `Low`), Phase (`Phase 1`–`Phase 4`), and sorting (`Priority`, `Most useful`, `Category`, `Name`).
- **Unlocked outfit preview & one-tap purchase:** Shows the top concrete outfit each item unlocks (e.g., `Unlocks: Blue denim shirt, Beige / stone chinos, Dark brown suede Chelsea boots`) and moves it directly into your owned wardrobe via `Bought`.

### 4. Pack (`Pack for a trip`)
- **Capsule optimizer:** Plans for `1–14` days across 4 trip types (`Casual`, `Work`, `Mixed`, `Family`) and selected season, with `Laundry available` and `Include gym kit` toggles.
- **Smart packing list:** Selects the fewest tops, bottoms, up to 2 shoes, up to 2 layers, watches, belts, gym kit, and travel essentials, plus a bag-size recommendation.
- **Day-by-day schedule & interactive checklist:** Tracks `Packed X of Y`, allows skipping (`×`) any piece so the itinerary re-plans without it (with `Bring back` recovery), and lets you add extra wardrobe items or custom text items (`Add to your bag`).

---

## Known Gaps & Planned Improvements

Right now the outfit engine relies mostly on text-matched `pairs` from the original wardrobe spreadsheet plus basic colour-family clash rules and name-derived heuristics. The main weak spots are **layering, weather awareness, and personal taste**.

### What to Add (in order of impact)

1. **Richer per-piece metadata**
   - **Current gap:** Pieces lack structured garment attributes; custom-added items only store `name` and `cat` (defaulting to `pairs: []` and matching everything equally), and formality/colour/season are guessed from item names.
   - **Improvement:** Add `shade` (`light`, `mid`, `dark`), `pattern`, `formality` (dressiness), `fabric weight`, and `fit` to each piece (pre-filled from names where clear, with ~10 pieces confirmed manually). This enables sharper rules (at most one pattern per outfit, no two statement colours, light bottom with dark top) and makes newly added pieces work accurately out of the box.

2. **Real multi-layering (`base` → `mid` → `outer`)**
   - **Current gap:** Outfits allow at most a single `layer` slot with no garment weight, cut, or hem-length awareness.
   - **Improvement:** Support up to two layers in strict order (`base`, `mid`, `outer`) with structural rules:
     - Only slim, cropped pieces go over a tee or polo.
     - The hoodie goes alone over a tee (no extra outer layer stacked over it).
     - Hems step down cleanly, or the outer layer is cropped.
     - Never layer a heavy piece underneath a light one.

3. **Weather & daily feel (`How it feels today`)**
   - **Current gap:** Broad `Season` chips plus a manual `Add a layer` checkbox do not reflect actual day-to-day temperature or cold indoor offices.
   - **Improvement:** Add one row—`Hot`, `Warm`, `Mild`, `Cool`, `Cold`—that automatically decides whether and how to layer (removing the `Add a layer` toggle) and accounts for cold AC offices.

4. **Personal taste & feedback loop**
   - **Current gap:** Scoring is purely rule-based; there is no way to hide bad pairings or train the engine on your preferences.
   - **Improvement:** Add `"Love it"` and `"Not for me"` actions on each outfit. Rejected looks disappear immediately, and the engine learns which pairings you prefer over time.

5. **Single-slot Swap button**
   - **Current gap:** You cannot swap one part of a generated outfit without picking a different card.
   - **Improvement:** On the **Wear today** outfit, let you swap just the shoes, layer, or accessory for the next best clash-free option.

6. **Complete & coordinated accessories**
   - **Current gap:** Socks and bags are omitted from outfit cards, and watch/metal/leather coordination is only partially modeled (e.g., gold watch gets a slight boost with brown shoes, but metal finishes aren't enforced consistently).
   - **Improvement:**
     - Add socks (`no-show` with sneakers, matched to trousers otherwise).
     - Keep metals consistent (`steel` with `steel`, `gold` with `brown`).
     - Match belt and shoe leather colours consistently.
     - Include a bag when you carry one.

### What Stays & Scope Notes

- **Pack** stays as a core tab for monthly travel.
- **Sharing, user accounts, and cloud storage** were never built (everything runs locally in `localStorage`), so nothing there needs removal. *(Note: because data is stored solely in `localStorage`, clearing browser storage will reset custom items, ownership toggles, and packing state until an export/backup option is added.)*
