# Camp Pursuit — Campsite Discovery & Scoring Engine

**Status:** Pre-build / Standup Spec  
**Parent project:** [UPPSS](https://github.com/andymccutcheon/uppss) (pickup truck scoring)  
**Stack (planned):** React + shadcn/ui v4 frontend, Python/Flask API backend

---

## Pitch

**Find campsites the way UPPSS finds trucks.** Paste a campground listing or search by location/rig specs, and get a scored evaluation that tells you whether a site actually works for your setup — not just whether it looks nice in photos.

---

## What it does

| Feature | Description |
|---|---|
| **Search** | Query campground APIs (Recreation.gov, Hipcamp, The Dyrt, public lands data) by location, dates, rig specs |
| **Evaluate** | Paste any campsite listing or URL → AI scores it against your RV/trailer profile |
| **Score** | Weighted scoring across: rig fit (length, hookups, clearance), road access, cell coverage, amenities, seasonality, reviews, value |
| **Compare** | Side-by-side comparison of scored candidates |
| **Book** | Deep-link to booking page on the source platform |
| **Reference** | Rig-specific guides: length limits, hookup types, generator rules, seasonal closures |

---

## Scoring categories (draft)

| Category | Weight | What it measures |
|---|---|---|
| Rig Fit | 30 | Max length, hookup types (30A/50A/water/sewer), pull-through vs back-in, clearance |
| Road Access | 20 | Paved vs gravel vs dirt, grade %, switchbacks, tunnel heights, last-mile notes |
| Cell & Connectivity | 15 | Verified cell coverage (Starlink-friendly?), wifi availability |
| Amenities | 15 | Restrooms, showers, dump station, potable water, fire rings, picnic tables |
| Reviews & Trust | 10 | Recent reviews, host responsiveness, photo count, verified stays |
| Value | 10 | Price per night vs regional average, fees, cancellation policy |

---

## Architecture (mirrors UPPSS)

```
camp-pursuit/
  frontend/              ← React + Vite + shadcn/ui (Dashboard, Search, Reference)
  reference/
    server.py            ← Flask API server
    search_config.json   ← default search params
  src/
    camp_scoring/        ← scoring engine
    campground_api/      ← API clients (Recreation.gov, Hipcamp, etc.)
    site_decode/         ← parse listing text into structured data
  deploy.sh              ← build + deploy script
```

---

## Data sources

| Source | Access | Notes |
|---|---|---|
| Recreation.gov | [RIDB API](https://ridb.recreation.gov/) (free, requires key) | Federal campgrounds, availability, photos |
| Hipcamp | Partner API (apply for access) | Private land, glamping |
| The Dyrt | No public API | Scraping or partnership |
| Campendium | No public API | Cell coverage data is the differentiator |
| iOverlander | JSON export, community-driven | Boondocking, dispersed camping |
| USFS / BLM | Open data portals | Free dispersed camping, MVUMs |

**Phase 1 recommendation:** Start with Recreation.gov RIDB API (largest dataset, free, well-documented) + iOverlander for dispersed camping.

---

## Key differences from UPPSS

| UPPSS | Camp Pursuit |
|---|---|
| Single API (MarketCheck) | Multiple APIs (Rec.gov, Hipcamp, etc.) |
| Vehicle specs are known (year/make/model) | Rig specs must be user-configured (length, hookups, clearance) |
| One-time purchase | Date-based availability + booking |
| Dealer listings are permanent-ish | Campsites come and go with seasons and reservations |
| Price is static | Price varies by date, demand, and platform |

---

## Phase 1 MVP scope

1. **Rig profile** — user enters RV/trailer specs once (length, height, hookup needs, tow vehicle clearance)
2. **Search** — Recreation.gov RIDB integration: find campgrounds by location, dates, rig specs
3. **Score** — basic scoring engine evaluating rig fit + amenities + cell coverage
4. **Dashboard** — search results as scored cards, expandable details
5. **Reference** — static guides (hookup types, generator etiquette, seasonal tips)

---

## Questions to answer before building

- [ ] Do we need user accounts, or is this a single-user tool like UPPSS?
- [ ] How do we handle date-based availability? (UPPSS doesn't deal with calendars)
- [ ] Is the RIDB API sufficient for Phase 1, or do we need Hipcamp day one?
- [ ] Cell coverage data: integrate an API (e.g., OpenSignal) or rely on user-reported data from Campendium/iOverlander?
- [ ] Host on spooky.local like UPPSS, or does this need to be accessible on the road? (If the latter, a cloud deploy like Fly.io or Render makes more sense)

---

## Related projects

- [UPPSS](https://github.com/andymccutcheon/uppss) — the architecture this project is based on
- [Recreation.gov RIDB API docs](https://ridb.recreation.gov/docs)
- [iOverlander API](https://ioverlander.com/api)
