# Claude Code Edit Log — Phitsanulok City Tour

This file is maintained by Claude Code to track every edit session.
Each entry includes: date, branch, files changed, and a summary of changes.

---

## 2026-05-01 — Branch: `P_branch1_Map`

### Files Changed
- `src/components/explore/ExploreSplitView.tsx` — Full rewrite
- `src/components/explore/MapView.tsx` — Updated props and map bounds

### Summary
**Explore Page Redesign** — per user design reference (Navios-style map app)

**ExploreSplitView.tsx:**
- Replaced old single-select category filter with multi-select category chips
- New categories: Cafe, Temple, Restaurant, Park, Bar, Workshop, Museum, Local shop
- Each category has a unique color and lucide-react icon
- Added "Near Me" checkbox — uses browser Geolocation API, filters places within 3 km (Haversine formula)
- Removed left-panel list; map is now full-screen on both mobile and desktop
- Category chips overlaid on top of map
- Clicking a map pin shows a bottom slide-up Place Card
- Place Card shows: photo, category badge, name, hashtags, phone number, close button
- Mock data: 1 place per category with hashtags and phone numbers
- Responsive: chips scroll horizontally on mobile, wrap on desktop

**MapView.tsx:**
- Added `maxBounds` prop to restrict map to Phitsanulok city area ([16.78, 100.20] → [16.87, 100.33])
- Added `onSelectId` callback prop — fires when a marker is clicked, returns place id
- Markers now fire `onSelectId` on click instead of opening a Leaflet Popup
- Zoom controls hidden on mobile (unchanged)

---

## 2026-05-01 (session 2) — Branch: `P_branch1_Map`

### Files Changed
- `src/app/[locale]/explore/page.tsx` — Header + layout fix

### Summary
**Explore Page Header & Scroll Lock**

**explore/page.tsx:**
- Added `pt-16` on mobile (`pt-0` → `pt-16`) so map container starts below the fixed Navbar instead of overlapping it
- Removed `hidden md:flex` from title — "Explore" heading now shows on all screen sizes
- Title style changed to `text-4xl md:text-5xl font-extrabold text-foreground tracking-tight` — matches "City Event Calendar" on Events page
- Removed the "Interactive Map" badge next to the title
- Page scroll is locked by `h-[100dvh] overflow-hidden` on `<main>`; Navbar and BottomNav are both `fixed` so body never overflows — no layout.tsx changes needed
