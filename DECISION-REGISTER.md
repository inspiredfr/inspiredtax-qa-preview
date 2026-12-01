# InspiredTax · Design Decision Register (master list)

**Version:** R9 · 2026-11-30 · maintained by Antigravity.
**Purpose:** the single list of everything the owner and the AI partners will decide, in which batch, and what's already settled. Any AI helping the owner MUST check this list before answering "should we decide X?".

---

## 1. Rules for the AI partner (Antigravity or Gemini): read first

### 1.1 When the owner mentions anything (a button, a colour, a behaviour…)
1. **Search this register** by keyword and by element (for example "button press" → 4.4, "glow" → 1.6).
2. **Found and `Open`:** say *"It's on the list: item 4.4, in Batch 4. Don't worry about it now."* If the owner states a preference, record it as a **Leaning** (for example "Leaning 4.4: wants a firm, satisfying press"), and carry it into the Ruling Card. Don't decide it early unless the owner insists.
3. **Found and `Ruled`:** state the ruling. Changing it is a **Change Request (CR)**: note what and why. Rulings are frozen to stop churn, so a CR is fine but must be deliberate.
4. **Found and `Locked`:** explain it's a correctness, privacy or accessibility fix, not taste. Its *appearance* can be restyled, but its *behaviour* stays.
5. **Not found:** say so plainly, then either:
   - **It fits a future batch:** add it as a new item (for example `4.N1 · Long-press on rows`) with the owner's words, and park it; or
   - **It's urgent, cross-cutting, or the owner wants it now:** run a mini-decision (2–3 options, a recommendation, one bold idea) and log it as `ADD-01`, `ADD-02`… in the Ruling Card.
6. **Product ideas** (features rather than design, for example "scan my IRP5"): put them in the **Ideas Parking Lot** (section 6), not in a batch.

### 1.2 How a batch session runs
- One question at a time, in plain language; short replies (the owner is on a phone or desktop).
- **Core questions** are discussed. **Quick confirms** list a recommended default: the owner says "fine" or changes it.
- Always offer the recommendation (★) **and** the bold idea (⚡). The owner has asked for innovative, left-field thinking; don't just defend the old design.
- Guardrails that can never be broken: text contrast ≥ 4.5:1 in Dark and Light; colour is never the only signal; tap targets ≥ 48 px; works at 360 px wide and at 200% text size; green = refund, red = "You owe SARS", amber = warning/delete; tax figures come from the engine (design never changes the maths); offline-first; no email, date of birth or tax reference stored.
- Finish with the **Ruling Card** (section 5).

### 1.3 Status legend
`Open` = to decide · `Ruled` = decided (frozen) · `Locked` = a correctness fix, not up for taste · `Confirm` = decided earlier, but the owner should re-confirm in the batch named

---

## 2. The batch sequence (dependency order)

| Batch | Topic | Status | Why this position |
|---|---|---|---|
| 0 | Engineering baseline (no taste decisions) | Pending owner merge | Puts all the fixes into the main app before any restyle |
| 1 | Personality, colour, surfaces and glow | **Ruled (R2)** | Affects every element |
| 2 | Type, icons and numbers | **Ruled (R3)** | Affects every element, after colour |
| 3 | Shell and navigation | **Ruled (R4)** | Sets the space every page gets |
| 4 | Selection, controls and tap feedback | **Ruled (R5)** | Components inside pages |
| 5 | Containers, feedback and motion | **Ruled (R6)** | Cards, sheets, snackbars, transitions |
| 6 | Data entry and saving | **Ruled (R7)** | Keypad, fields, save and undo |
| 7 | Heroes and page compositions | **Ruled (R8)** | Assembles 1–6 into pages |
| 8 | Flows, onboarding and page order | **Ruled (R9)** | Assembles pages into journeys |

---

## 3. The register

★ = Antigravity's current recommendation · ⚡ = bold or left-field option · *Now* = the latest test build (v4-iter3) unless stated

### Batch 0: Engineering baseline (owner confirms only)

| ID | Item | Status | Notes |
|---|---|---|---|
| 0.1 | Land all Tier 0 and Tier 1 fixes from `37674560` into `main` | In progress (PR branch) | Clean Tier 0/1 fixes without `debug.log` or superseded visual styles; owner merges (`WR-13`) |
| 0.2 | PIN length 4–8 digits and auto-lock after 5 idle minutes | **Ruled (R9)** | Confirmed keep |
| 0.3 | Retire C7 ("Undo after the estimate changed the year") | **Ruled (R9)** | Confirmed retire synthetic `seedNewYearEstimates` / `undoNewYearEstimates` workaround |
| 0.4 | Phone test of the own keypad (TalkBack, paste, hardware keyboard) | Open | Risk known since Round 2 (`D37`) |
| 0.5 | CLEAN-1 (no migrations) ends once v8.37 reaches anyone | Note | Later design changes to stored data will then need migrations |
| 0.L | Every Tier 0/1 fix in the audit's preservation ledger | Locked | Behaviour stays; look may change |

### Batch 1: Personality, colour, surfaces and glow — **Ruled (R2, frozen)**

| ID | Item | Status | Ruling (R2) |
|---|---|---|---|
| 1.0 | **North Star**: 3 words for how the app should feel | **Ruled (R2)** | **Confident · Precise · Clear** |
| 1.1 | Surfaces: how cards sit on the background | **Ruled (R2)** | **D — Glass** (`v8.36.1` dark glass cards on near-black canvas; crisp pure-white cards in Light) |
| 1.2 | Area colours (Income / Deductions / Tax / Balances) | **Ruled (R2)** | **D — Fjord** (Income teal, Deductions sky, Tax blue, Balances platinum grey) |
| 1.3 | Green/red/amber used only for money and warnings | **Ruled (R2)** | **Yes + stricter**: green (refund), red ("You owe SARS"), amber (warning/delete) strictly for SARS money outcomes and risks; non-money positive/progress/active states use brand cyan |
| 1.4 | "Saved" tick colour | **Ruled (R2)** | **Neutral quiet tick** (uncoloured grey/white tick; no second green; amends C5) |
| 1.5 | Light-mode background | **Ruled (R2)** | **Warm paper white** (subtle warm alabaster/off-white Light canvas with pure white cards, tuned to pair cleanly with Fjord and maintain ≥ 4.5:1 contrast) |
| 1.6 | Glow | **Ruled (R2)** | **Dark-only subtle background glow with gentle outcome tint behind hero** (brand cyan while building, soft emerald for refund, muted red when owing SARS); zero glow on cards; Light mode stays 100% glow-free warm paper |
| 1.7 | Brand accent hue and strength | **Ruled (R2)** | **8.36.1 bright cyan `#1ADDE3` (Dark) / deep teal `#097C82` (Light)** |
| 1.8 | Depth model: what separates layers | **Ruled (R2)** | **Hairline borders + tonal steps, almost no shadows** |
| 1.9 | Corner-radius family | **Ruled (R2)** | **Cards 16 px · buttons 14 px · chips full pill · sheets 24 px** |
| 1.10 | Theme on first launch | **Ruled (R2)** | **Follow phone theme on first launch (Dark/Light)** |
| 1.11 | Chart colours (donuts, bars) | **Ruled (R2)** | **Shades of each Fjord area hue** |

### Batch 2: Type, icons and numbers — **Ruled (R3, frozen)**

| ID | Item | Status | Ruling (R3) |
|---|---|---|---|
| 2.1 | Font pairing | **Ruled (R3)** | **Option A — Inter (body/UI) + Space Grotesk (titles & hero/amount figures)** |
| 2.2 | Type scale (hero, title, body, caption) | **Ruled (R3)** | **6 fixed type sizes only; 12 px minimum floor (Locked)** |
| 2.3 | Headings tinted by area (II.c) | **Ruled (R3)** | **Neutral headings** (drop II.c area-tinted headings); tint only tiny eyebrows or accent lines |
| 2.4 | How amounts look (tabular digits, cents, size steps) | **Ruled (R3)** | **Option A — Bold hero + tabular digits everywhere; cents only on statements & muted small cents where exact SARS cents matter (whole Rands on hero & area cards)** |
| 2.5 | Money words: "Refund due" / "You owe SARS", never signed | **Ruled (A4)** | **"Refund due" / "You owe SARS", never signed** |
| 2.6 | "R 48 000" format (space separator) | **Ruled (A7)** | **Space separator (`R 48 000`)** |
| 2.7 | Empty or zero amounts | **Ruled (R3)** | **Keep `"R —"` for empty/zero amounts (with `"Not added yet"` subtext)** |
| 2.8 | Icon style (weight, fill on active, size) | **Ruled (R3)** | **Outline icons at rest, filled when active** |
| 2.9 | Icon chip shape behind icons | **Ruled (R3)** | **Option A — Flat rounded-square icon chips, no lip** |
| 2.10 | Labels and eyebrows: UPPERCASE or Sentence case | **Ruled (R3)** | **Sentence case everywhere; UPPERCASE only for tiny eyebrows** |
| 2.11 | Voice of microcopy | **Ruled (R3)** | **Plain, warm, short microcopy voice** |
| 2.12 | Large text / Easy View reflow | **Locked (REFLOW-1)** | **Reflow on one layout** |

### Batch 3: Shell and navigation — **Ruled (R4, frozen)**

| ID | Item | Status | Ruling (R4) |
|---|---|---|---|
| 3.1 | Top app bar layout | **Ruled (R4)** | **Compact 54 px top app bar, always compact (as in A/C)** |
| 3.2 | Sticky chrome budget (most screen kept for content) | **Ruled (R4)** | **Sticky chrome budget ≤ 120 px combined (top + bottom nav) at 360×740 (~605 px content room)** |
| 3.3 | Sub-tabs inside a section (e.g. Income › Salary / Rental) | **Ruled (R4)** | **One scrolling sub-tab row inside sections (as in A/B)** |
| 3.4 | Sub-tabs on scroll | **Ruled (R4)** | **Sub-tabs scroll away on scroll down, return on a flick up** |
| 3.5 | Tax-year control (currently 2 controls that do different things) | **Ruled (R4)** | **ONE `2026/27 ▾` pill in top bar → opens single sheet (active year, Quick Tax Facts, "Change year")** |
| 3.6 | Bottom nav style (active indicator, icons, labels) | **Ruled (R4)** | **Material 3 pill behind the active bottom-nav icon (as in A)** |
| 3.7 | Live outcome ("impact") bar | **Ruled (R4)** | **Live outcome ("impact") bar above nav shown ONLY while editing (as in A)** |
| 3.8 | Page help ⓘ placement | **Ruled (R4 / B13)** | **Page help ⓘ kept in the top app bar (B13)** |
| 3.9 | More page grouping and order | **Ruled (R4)** | **Keep grouped list, reordered by how often used** |
| 3.10 | Back behaviour (Android back, swipe-back) | **Locked (`backAction` fix) / Open look** | **Behaviour Locked (`backAction` fix); look Open** |
| 3.11 | Privacy: hide amounts quickly | **Ruled (R4)** | **None (top bar holds only `2026/27 ▾` and ⓘ)** |
| 3.12 | Backup/offline status indicator | **Ruled (R4)** | **Small status dot on More tab only when at risk** |
| 3.13 | Five nav destinations and their order | **Ruled (MORE-1)** | **Five nav destinations and order frozen (`MORE-1`)** |

### Batch 4: Selection, controls and tap feedback — **Ruled (R5, frozen)**

| ID | Item | Status | Ruling (R5) |
|---|---|---|---|
| 4.1 | Selectable row layout (icon, text, control) | **Ruled (R5)** | **Hybrid** — full-width rows by default (`REFLOW-1` safe); 2-column tappable cards for 2–4 short-label pickers (collapses to 1 column at 200% text) |
| 4.2 | **Selected-state cue** | **Ruled (R5)** | **Soft cyan tint + crisp cyan border + right `✓` badge + left icon switches from outline (at rest) to filled (when selected)** |
| 4.3 | Rest (unselected) state | **Ruled (R5)** | **Plain row (`1 px` hairline border), outline icon in muted tone, empty control** |
| 4.4 | **Pressed / tap feedback** (all buttons and rows) | **Ruled (R5)** | **Quick press-in (`scale 0.97`, `90 ms`) + haptic tick (no lip bounce)** |
| 4.5 | Disabled state | **Ruled (R5)** | **`40%` opacity + tapping shows a plain *"why"* hint** |
| 4.6 | Focus ring (keyboard / TalkBack) | **Ruled (R5)** | **`2 px` brand cyan ring, `2 px` offset** |
| 4.7 | Single choice vs multiple choice: visually different | **Ruled (R5)** | **Segmented pill bar for 2–3 short single choices; `◉` radio rows for 4+ single choices; `✓` cards/rows (4.2) for multi-select** |
| 4.8 | Yes/No questions | **Ruled (R5)** | **Material 3 switch for settings; segmented `No \| Yes` pill for critical tax rules; `✓` tick row for optional *"tick if applies (blank = No)"* flags** |
| 4.9 | Switches | **Ruled (R5)** | **Material 3 switch in brand cyan (`#1ADDE3` Dark / `#097C82` Light)** |
| 4.10 | Button hierarchy (primary / tonal / outline / text) | **Ruled (R5)** | **Strict hierarchy — max ONE full-width Primary CTA per screen, plus Tonal, Outline/Text, and Amber destructive (4.11)** |
| 4.11 | Destructive buttons | **Ruled (C4 / R5)** | **Amber (`C4`) — restyled to `14 px` radius (1.9) + `4.4` press-in** |
| 4.12 | Chips and pills (status, filters, still-to-add) | **Ruled (R5)** | **One full-pill shape (1.9), three tones only — Neutral (default/still-to-add), Cyan (active), Amber/Outcome (warnings or SARS money only, per 1.3)** |
| 4.13 | ⓘ info buttons behaviour | **Ruled (R5)** | **Always opens a rising bottom sheet** |
| 4.14 | Haptics vocabulary | **Ruled (R5)** | **Light tick on select/nav/keypad, double tick on save, firm pulse on delete/error + Display off-switch** |
| 4.15 | Long-press on rows | **Ruled (R5)** | **Long-press triggers light haptic tick and opens quick edit / `⋮` action sheet (keeping visible `⋮` button for accessibility)** |

### Batch 5: Containers, feedback and motion — **Ruled (R6, frozen)**

| ID | Item | Status | Ruling (R6) |
|---|---|---|---|
| 5.1 | Card style (padding, border, radius from 1.9) | **Ruled (R6)** | **One card style (`16 px` radius, `16 px` padding, `1 px` hairline border) + one "hero" variant** |
| 5.2 | Spacing scale | **Ruled (R6)** | **`4/8 px` grid, `16 px` page margins** |
| 5.3 | Expandable/collapsible cards: look, chevron, default, memory | **Ruled (R6)** | **Hybrid** — closed by default + rotating `›` chevron (remembers state) for detail breakdowns; **Peek** (2 summary lines visible) on key summary cards |
| 5.4 | List rows (`64 px`), row actions (`⋮` vs swipe) | **Ruled (R6 / A15)** | **`64 px` min height, `⋮` menu + swipe (plus `4.15` long-press)** |
| 5.5 | How capture forms open | **Ruled (R6)** | **Rising bottom sheets (`24 px` radius) for short forms (1–4 fields); dedicated full page for long multi-code forms (e.g. IRP5)** |
| 5.6 | Confirm dialogs | **Ruled (A9 / R6)** | **Centred `16 px` card, plain question, amber destructive button (`4.11`) on the right** |
| 5.7 | Snackbars and toasts (place, duration, Undo) | **Ruled (R6)** | **Above the bottom nav, `5 s` duration, `Undo` link on the right** |
| 5.8 | Empty states | **Ruled (R6)** | **One plain line + Tonal `+ Add` button + quiet Kat mark (matching `5.14`)** |
| 5.9 | Loading and skeletons | **Ruled (R6)** | **Quiet ghost lines that fill in** |
| 5.10 | Page transitions | **Ruled (R6)** | **"Snappy budget": all motion `≤ 180 ms`, zero decorative idle loops, respects *Reduce motion*** |
| 5.11 | Row expands into its page (container transform) | **Ruled (R6 / C2)** | **Keep container transform, sped up to `≤ 180 ms` (`5.10`)** |
| 5.12 | Count-ups on figures | **Ruled (R6)** | **Only animate (`≤ 180 ms`) when your own edit changes the figure** |
| 5.13 | Celebration moments (complete return, refund) | **Ruled (R6)** | **Hero number "lands" (`180 ms` settle) + double-tick haptic (`4.14`) + Dark-only hero glow (`1.6`)** |
| 5.14 | Kat mascot's role | **Ruled (R6)** | **Reward row and empty states only (quiet; removed from lock/sign-in)** |
| 5.15 | In-page section headers and dividers | **Ruled (R6)** | **Small UPPERCASE eyebrow (`2.10`) + breathing space, no divider lines** |

### Batch 6: Data entry and saving — **Ruled (R7, frozen)**

| ID | Item | Status | Ruling (R7) |
|---|---|---|---|
| 6.1 | Number keypad look and layout (`000`, `⌫`, `Clear`, `Done`, `Prev/Next`) | **Ruled (R7)** | **Compact 4-column keypad (`1–9` + side `⌫`, `Clear`, tall brand-cyan `Done`; `Prev/Next` on editing bar above)** |
| 6.2 | Own keypad vs phone keyboard for amounts | **Ruled (`D5 B`, pending `0.4` test)** | **Custom keypad for amounts (`D5 B`); look via `6.1`** |
| 6.3 | Active field highlight while typing | **Ruled (R7)** | **`2 px` brand cyan outline + label stays visible above the keypad** |
| 6.4 | Showing the tax effect while typing | **Ruled (R7)** | **Compact green/red inline delta pill right next to the active field label while typing + `3.7` editing live outcome bar** |
| 6.5 | Save model (`Done` saves, outside tap saves, `Keep/Discard`) | **Ruled (`S1` / `A8`)** | **Behaviour locked (`S1`/`A8`); look restyled only** |
| 6.6 | Saved confirmation | **Ruled (R7)** | **Quiet neutral tick (`1.4`) that fades out cleanly (no toast) + double-tick haptic (`4.14`)** |
| 6.7 | Undo/Redo affordance | **Ruled (R7)** | **Snackbar `Undo` (`5.7`) + `Redo` in the `⋮` menu** |
| 6.8 | Validation and errors | **Ruled (R7)** | **Inline directly under the field, error/amber tone + warning icon, plain words** |
| 6.9 | Date entry | **Ruled (`D2`: Day/Month/Year)** | **Behaviour locked (`D2`); look restyled only** |
| 6.10 | Steppers (e.g. medical members) | **Ruled (R7)** | **`− / +` buttons at `48×48 px` with tabular count in the centre** |
| 6.11 | Text input bar (`Prev/Next` over the phone keyboard) | **Ruled (R7)** | **Keep compact IME bar above text inputs** |
| 6.12 | Field labels | **Ruled (R7)** | **Fixed label (`≥ 12 px`) always above the box (with right-hand slot for `6.4` delta pill)** |
| 6.13 | Example/placeholder text | **Ruled (R7)** | **Muted grey hint in spaced Rand format (`"e.g. R 25 000"`)** |

### Batch 7: Heroes and page compositions — **Ruled (R8, frozen)**

| ID | Item | Status | Ruling (R8) |
|---|---|---|---|
| 7.0 | Rule: one hero figure per screen (`G1`) | **Ruled (R8)** | **Hard rule across every screen (`G1`)** |
| 7.1 | Dashboard composition | **Ruled (R8)** | **D — "One answer, one next step"**: giant Refund/Owe hero + progress line + ONE `"Next: …"` primary CTA + quiet reward strip + Fjord area tiles below |
| 7.2 | Dashboard hero form | **Ruled (R8)** | **Clean horizontal progress line directly under the giant `Space Grotesk` Rand hero figure** |
| 7.3 | `.quick` 3-tile row above the hero | **Ruled (R8)** | **Removed from above the hero (and update the code/test anchor cleanly instead of `OD-4`)** |
| 7.4 | Reward strip | **Ruled (R8)** | **Quiet single row just below the hero card with Kat (`5.14 A`)** |
| 7.5 | Next-step checklist | **Ruled (R8)** | **Show 1 next step in the hero CTA + quiet `"+ N more"` sheet trigger** |
| 7.6 | Income/Deductions overview | **Ruled (R8 / `UXR2-5`)** | **Thin Donut + centre total + tappable legend in Fjord shades (`1.11`)** |
| 7.7 | Tax Return page (was 5 versions of the answer) | **Ruled (R8)** | **One hero answer + one interactive SARS Assessment Ledger waterfall (tap any line to trace sources & formula in a bottom sheet per `G2`), rates & brackets collapsed below (`5.3`)** |
| 7.8 | Provisional page | **Ruled (R8 / `B6/D8`)** | **Keep IRP6 hero + timeline; trim duplicate cards (down from 7)** |
| 7.9 | Projection page | **Ruled (R8 / `B7/D9`)** | **Keep bar chart (re-tinted to Fjord hues `1.11`)** |
| 7.10 | Optimise page | **Ruled (R8)** | **Single hero potential saving + opportunities sorted biggest Rand saving first** |
| 7.11 | Profile page (4 sections) | **Ruled (R8 / `D10`)** | **Keep 4 sections, restyled to R2–R7 cards & segmented controls** |
| 7.12 | Charts style (donut thickness, labels, legends) | **Ruled (R8)** | **Thin donut, centre total, tappable legend, Fjord area shades (`1.11`)** |
| 7.13 | Statement / waterfall style | **Ruled (R8 / `G4`)** | **Ledger lines with right-aligned tabular amounts (`.00` cents per `2.4`)** |
| 7.14 | Goal-lens effect on Dashboard | **Ruled (R8 / `LENS-1`)** | **Keep — reorders/prioritises your Dashboard `"Next: …"` action** |
| 7.15 | Premium/paywall presentation | **Ruled (`B1, B3, D11`)** | **Behaviour locked; look restyled only** |
| 7.16 | Backup page and risk nudge | **Ruled (`B4/B5`)** | **Behaviour locked; look restyled (pairs with `3.12` More dot)** |

### Batch 8: Flows, onboarding and page order — **Ruled (R9, frozen)**

| ID | Item | Status | Ruling (R9) |
|---|---|---|---|
| 8.1 | Welcome screen | **Ruled (R9)** | **`v4` compact welcome (`A`) → flows straight into `onboarding-redesign-v2` (`B`, restyled to R2–R8), pulling `C`'s live estimate preview into Steps 3–4** |
| 8.2 | Onboarding structure | **Ruled (R9)** | **4-step `onboarding-redesign-v2` flow (restyled to R2–R8) with live estimate building in Steps 3–4** |
| 8.3 | Question style (tick what applies, blank = No) | **Ruled (`ONBOARD-1` / R9)** | **Pure `"tick what applies, leave blank if none"` (`ONBOARD-1`); no extra `"None of these"` row** |
| 8.4 | Rough-figures step | **Ruled (`D7`)** | **Behaviour locked (`D7`); look restyled to R2–R7** |
| 8.5 | First-estimate reveal | **Ruled (R9)** | **Hero number lands (`5.13`) + `"Here's how"` ledger statement (`G4`)** |
| 8.6 | PIN timing (after answers) | **Ruled (`A13 B`)** | **Behaviour locked (`A13 B`); look restyled (no Kat on lock screen per `5.14`)** |
| 8.7 | Skip path | **Ruled (`D9 C`)** | **Behaviour locked (`D9 C`); quiet text action on Welcome** |
| 8.8 | Residency gate | **Locked behaviour / Ruled (R9) copy** | **Residency gate behaviour locked; plain copy (`2.11`) with segmented `No \| Yes` pill (`4.8`)** |
| 8.9 | Page order inside each tab | **Ruled (R9)** | **Order sub-tabs by everyday frequency (`Overview` first, then most-used SA taxpayer items)** |
| 8.10 | Year-end close-out and submitted years | **Ruled (`B9a/B9b`)** | **Behaviour locked (`B9a/B9b`); look restyled only** |
| 8.11 | Navigation depth | **Ruled (R9)** | **Max 2 levels below a tab (`Tab → Detail → Sheet/Form`)** |
| 8.12 | Fate of the `onboarding-redesign-v2` mockup | **Ruled (R9)** | **Adopt into the main app (restyled to R2–R8 tokens/components per `8.1`/`8.2`)** |

---

## 4. Cross-cutting rules (adopted as batches rule them)
G1 one hero per screen · G2 every figure opens to its source · G3 effect shown while typing · G4 statements read as ledgers · no raw colour values outside tokens · one component per pattern (one row, one card, one chip) · motion budget ≤ 180 ms, no decorative motion (from 5.10) · chrome budget ≤ 120 px combined at 360×740 (from 3.2) · max ONE primary CTA per screen (from 4.10).

## 5. Ruling Card (filled in at the end of each session)

```text
RULING CARD · Batch __ · Register version R__
Rulings:        <ID>: <choice> (one line each)
Leanings:       <ID>: <owner preference noted for a later batch>
New items:      <ID or ADD-##>: <what> → <batch or decided now: choice>
Change requests:<ID>: <from> → <to>, because …
Parking lot:    <product ideas>
Confidence:     sure / fairly sure / try it and see
```

## 6. Ideas Parking Lot (features, not design: not decided in batches)
- Photo-scan an IRP5 to fill the certificate (offline text recognition)
- Provisional-tax reminders before the August and February deadlines
- Home-screen widget showing the refund/owe figure
- Share a one-page "my return summary" PDF with an accountant
