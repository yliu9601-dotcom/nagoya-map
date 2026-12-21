# 名古屋・岐阜 旅行地圖

A single-file trip map for a Nagoya / Gifu trip (2027-01-20 → 01-24), shared with friends.
Live site: https://yliu9601-dotcom.github.io/nagoya-map/ (GitHub Pages, deployed from `main`, root folder).

## Layout
- `index.html` is the whole app: CSS, SVG icon sprite, data and JS in one file. No build step, no dependencies.
- UI text is Traditional Chinese (zh-Hant). Keep it that way.

## Where things live in `index.html`
- `CATS` – place categories and colours. `D` – the places: `[cat, icon, name, sub, lat, lon, googlePlaceId, note, searchQuery?]`.
  Icons are `<symbol id="i-…">` entries in the SVG sprite at the top of `<body>`.
- Geography is hand-drawn and approximate: `HONSHU`/`HOKKAIDO`/… coastlines, `PREF` seeds (prefecture shapes are a
  Voronoi tessellation of those seeds clipped to land), `ROADS`, `EXPWY`, `JR`, `PARKS`, `RIVERS`.
- `LINES` – subway lines with station lists; station codes (H10, M05…) are generated from list order.
- Projection: Web Mercator, `px(lat, lon)` → world units. `k`, `tx`, `ty` are the view (scale + offset).

## Rendering model (keep it, it is what makes zoom smooth on phones)
- `quick()` runs during pan / pinch / wheel / fly: it only sets a CSS transform on `#stage` (GPU-scaled cached picture;
  the SVG is drawn with 50% overscan on every side). It rebases by calling `apply()` when the cached picture would get
  too blurry or the overscan runs out.
- `apply()` does the real redraw: world transform, counter-scaled pins/labels/stations, clustering, scale bar, tiles.
  Called ~160 ms after motion stops.
- Street basemap: GSI pale tiles (`cyberjapandata.gsi.go.jp`) loaded as SVG `<image>` from zoom `k >= 1`.
  Below that the coloured prefecture map shows. If tiles can't load (e.g. inside a claude.ai artifact, which blocks
  remote images) it falls back to the hand-drawn map and stops retrying until the 街道底圖 button is pressed.

## Per-viewer state
Favourites, day assignments and theme live in `localStorage` (one browser only). A plan is shared through the URL hash
`#plan-<one digit 0-5 per place, in D order>`; changing the order of `D` breaks old shared links.

## Checking changes
Open `index.html` in a browser (a local file works; tiles need network). Test at phone width (~390px) and desktop.
After editing, push to `main` and GitHub Pages republishes in about a minute.
