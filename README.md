# Multi-Route Profile Comparison (路線剖面比較)

Put the distance–elevation profiles of several hiking routes on one chart and save it as A4 portrait or landscape JPG pages at 300 dpi.

**Live demo:** https://shainyhsu.github.io/multi-route-profile-comparison/

## Features

- Load any number of GPX, KML or KMZ files; the chart draws the top 10 (each route can also be left off the chart). The first is the main route, shaded by grade every 100 m; drag a route by its handle to reorder the list or make it the main route
- Vertical axis is the elevation relative to the start: every line begins at 0 km and 0 m, so the chart compares steepness and length; actual elevations are written next to the place names (start, high point and end of the main route, end of every other route)
- Elevations come straight from each GPX file; only points without elevation data are filled in from the Ministry of the Interior’s 20 m digital terrain model (Taiwan)
- High-contrast line colors for screens, plus a distinct dash pattern for every comparison line so the chart still reads on a black-and-white laser printer; light colors get a dark outline, lines get a white edge where they cross the grade bands, and labels over the bands sit in framed boxes
- Save link or .json file to move everything to another device
- Live profile editor: tap a line to trim before or after a spot, add a point, rename a point and see its elevation; slide sideways to move along the line
- Print layout: true-scale (1:1) profile, elevation profile with pack-load spans, legend, route notes, grade bands with pack loads, and a distance-by-grade table with the steepest 300 m and 1 km
- A4 at 300 dpi (portrait 2,480 × 3,508 px, landscape 3,508 × 2,480 px) with 10 mm print margins; the landscape profile spans the full page width; longer content continues onto additional pages
- Per route: section by waypoint or km, reverse, scale to the posted trail distance, names and short name, line color and style, pack load (full pack or daypack, and its weight: fixed, a range, or changing along the way, the same numbers as the load card), grade-table option, notes, and which points to mark
- Load comparison card: body weight, age group and sex, each route’s pack weight (a fixed weight or a range, changing along the way if needed) and time, and a comparison route give every charted route’s uphill work (kJ) and its energy, shown apart as activity plus resting, with full route names and the distance walked above 3,000 m; saved as one tall card up to 2,480 px wide (JPG or PDF). Activity energy is worked out every 20 m from walking speed, grade, pack weight and trail surface: Santee et al. 2001 (Pandolf 1977 with its downhill correction, the last term as corrected by Looney, Santee et al. 2018) up to 8% grade either way, the LCDA backpacking equation (Looney et al. 2019, 2022) from 12%, and a smooth blend between. The walking speed is Tobler’s hiking function on the grade of every 20 m, the same for every route, so known and new routes compare on one footing; a walked route can calibrate it (its walked moving time ÷ Tobler’s, applied to every route). The terrain factor is the surface picked for each route (forest road 1.0, trail 1.1, roots & rocks 1.5, muddy grass path 1.6), or each segment’s when Hike Time Estimator’s segment times are loaded. Resting is the basal metabolic rate (Schofield 1985) × time: the time typed, else Hike Time Estimator’s, else an estimate from the walked route’s pace and stops (marked est.); with no time, activity energy only. The card notes that the energy cost rises over a long carry (Patton et al. 1991)
- Traditional Chinese / English interface (English uses official or established English place names and American usage); light/dark page (dark by default, shared with the other tools); the card itself is always light for printing and sharing
- Three tabs on a phone (Routes, Card, Load) in a bar at the bottom, as in Hike Time Estimator; on laptops and desktops the routes stay in the left column and the right column switches between the profile card and the load comparison

## How to use

1. Open the link above (fully client-side; files are not uploaded to a server)
2. Add GPX or KML files, or try the sample
3. Adjust each route and the card settings
4. Download the JPG pages, or share them from a phone; Share PDF puts all pages in one PDF file at the same 300 dpi
5. For the load card, open Load (on a wide screen, Load comparison) and enter the body weight, age group and sex, and each route’s pack weight (tap a route to open its row) (the pack weights are also in each route’s Adjust). Energy needs no extra file: pick each route’s terrain. To calibrate the pace and estimate times, open a route you have walked in Hike Time Estimator with its timed record loaded, press Download segment times, load that file under Segment times in that route’s row, and choose it under Pace. Segment times for the other routes are optional (each segment’s terrain and the planned time). Download or share the card the same way

## Tech

Single HTML page on GitHub Pages. No backend, no install. Terrain data: Ministry of the Interior 20 m grid digital terrain model; tiles converted by OsmHackTW terrain-rgb in 2023, released under the Open Government Data License (https://data.gov.tw/license).

## License

Copyright (c) 2026 Shainy Hsu. All rights reserved. See [LICENSE](LICENSE).

## Version history

Newest first. Times are Taiwan time (UTC+8). Also kept in [CHANGELOG.md](CHANGELOG.md).

- V26 | 2026-12-13 18:44 | Energy without segment times: every route walks at Tobler’s pace on each 20 m, the same for all, so a planned route compares with a walked one on one footing. A walked route with its segment times can calibrate the pace for every route (its walked moving time ÷ Tobler’s) and gives the stop share that estimates the times of routes without one (marked est.). Each route picks its terrain (forest road, trail, roots & rocks, muddy grass path); segment times from Hike Time Estimator are optional and add each segment’s terrain and the planned time.
- V25 | 2026-12-13 18:12 | Tabs: on a phone, Routes, Card and Load open one at a time from a bar at the bottom (as in Hike Time Estimator); on a wide screen the routes stay on the left and the right column switches between the profile card and the load comparison. In the load comparison each route is one row showing its uphill work, energy, pack weight and time, opened to set them; body weight, age group and sex sit together above the routes, the comparison route below them. The orientation switch is only as wide as its choices.
- V24 | 2026-12-13 14:46 | New load comparison card: body weight, age group and sex, each route's pack weight (fixed, a range, or changing along the way) and time, and a comparison route give every charted route's uphill work (kJ) and its energy as activity plus resting (Schofield 1985), shown apart, with full route names and the distance walked above 3,000 m, on one tall card to download or share as JPG or PDF. Activity energy is worked out every 20 m from speed, grade, pack weight and trail surface (Santee et al. 2001 up to 8% grade, the LCDA backpacking equation from 12%, blended between), with the speed taken from segment times loaded from Hike Time Estimator; a route without them shows work only. Only uphill work is listed: downhill work beside it was easy to add or subtract, and on a round trip the two are equal; the descent stays in each route's line. The pack load in each route's Adjust is now these pack weights, so the profile card's label follows them (older texts such as "13–17 kg" are converted). The output buttons stay on one line on phones, and the multi-page download reads "Download 3 JPGs". The Share button no longer shows in browsers that cannot share.
- V23 | 2026-12-06 07:03 | The note on a very long save link says messaging apps may cut it, without naming one app.
- V22 | 2026-12-04 23:12 | New Share PDF button next to Share (Download PDF where the browser cannot share it): all A4 pages in one PDF file, each page's JPG put in unchanged, so a messaging app that compresses images passes the full 300 dpi pages on. The JPG buttons are unchanged.
- V21 | 2026-11-25 09:35 | The light/dark switch now also keeps <meta name="color-scheme"> in step with the theme, as Modern Web Guidance asks; colors and layout unchanged.
- V20 | 2026-11-25 09:01 | Modern Web Guidance cleanup, results and layout unchanged: JSZip, loaded only for KMZ files, is checked with Subresource Integrity, and two lists are cleared with replaceChildren() instead of innerHTML.
- V19 | 2026-11-13 09:36 | Added a classic favicon.ico tab icon for older browsers and search tools.
- V18 | 2026-11-13 09:20 | Added a tab icon and an "All tools" link in the footer; the GPX upload has a label for screen readers.
- V17 | 2026-11-13 07:40 | The A4 share picture fills its pages: when it runs just over a page (up to about 18%), the whole layout is shrunk to fit one page fewer, and the room left on a nearly full page is spread between its parts instead of sitting blank at the bottom
- V16 | 2026-11-13 01:40 | One link per comparison: sharing again after changes asks whether to update the old link (everyone who has it opens the new version) or make a new one. The save panel and picture footer show the case code, version and time
- V15 | 2026-11-12 23:15 | Profile editor can zoom: + and − buttons (or a two-finger spread on a phone) show a shorter stretch with its own height scale, so taps land where you mean; sliding to the edge scrolls along, ◀▶ steps get finer, and "Show all" goes back
- V14 | 2026-11-12 21:20 | Mirror: points on the way back now take the name and on/off setting of the same point on the way out (rename either one and both change), and the high point is marked on the way back at its mirrored spot
- V13 | 2026-11-12 20:25 | Mirror fixes: the old end becomes a turnaround point in the middle (named by the end name, or Turnaround), the end always shows the start name, and points you added on the one-way line now show on the way back too
- V12 | 2026-11-12 19:30 | Mirror option next to Reverse: the route comes back the same way, so the line ends where it started and named points show on the way out and back; on phones the docked profile editor now always opens expanded, and when hidden it shows a large colored "Open profile editor" button
- V11 | 2026-11-11 16:55 | Card legend now lists every route (main route first), each with a length bar under it on the same km scale as the profile, showing the pack load; the span arrows above the elevation profile are gone
- V10 | 2026-11-11 16:40 | Reverse now swaps the start and end names on every route (typed names and named points), and a route named like "A-B" or "A→B" becomes "B-A"; an end with no name is labeled Destination (目的) instead of the route name
- V9 | 2026-11-11 16:20 | Notes moved to a ? button in the header, next to Save; each route's settings now end with a Collapse button, so you don't have to scroll back up to close them
- V8 | 2026-11-11 11:45 | Pasting a save link into a tab that already has the page open now loads it too (before, only a fresh open did)
- V7 | 2026-11-11 11:25 | Save links are now short (about 90 characters): the save is encrypted in your browser, only the scrambled copy is stored online, and the key stays in the link, so whoever has the link can open it without signing in; the full link is used if the short one can't be made
- V6 | 2026-11-11 10:07 | New license terms: free to use in a browser for personal, work, school or club use, and the results you make are yours to share; copying, paid services built on it, and AI training need written permission. A License link sits at the bottom of the page
- V5 | 2026-11-11 09:15 | Save button: share or copy a save link, or download and open a .json file, to move the routes and settings to another device (it still autosaves in the browser)
- V4 | 2026-11-10 23:15 | Trim right at a named point (the point becomes the new start or end); sliding along a line no longer snaps back to nearby points; Duplicate button adds the same GPX again so each copy can be trimmed to its own section, starting from 0 km
- V3 | 2026-11-10 10:40 | Live profile editor above the card: tap any line to trim the part before or after that spot, add a named point, rename or hide a point, and read its elevation; card settings and preview merged into one panel; on a phone or tablet held upright the editor is docked at the bottom (with Hide) so it stays in view while editing routes
- V2 | 2026-11-10 09:35 | Route limit raised: add more than 10 GPX files and the chart draws the top 10 (with a per-route Show on the chart option); the sample routes make way for the first files you add; drag routes by the numbered handle to reorder or change the main route; three more line colors and dash styles for 10 lines
- V1 | 2026-11-10 07:51 | First version: up to 7 GPX/KML routes on one profile, elevation relative to the start with actual elevations next to place names, GPX elevations with DTM filling gaps, high-contrast colors plus dash patterns for black-and-white printing, 1:1 profile, grade bands with pack loads, distance-by-grade table, A4 portrait/landscape JPG at 300 dpi with additional pages when needed, Chinese/English, light/dark page
