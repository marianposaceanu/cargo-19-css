# Changelog

## 1.5.2 — 2026-12-06

- Removed secondary-tab checkmarks and their reserved space; centered the labels horizontally and vertically while preserving the 44px minimum touch height.

## 1.5.1 — 2026-12-06

- Refined secondary tabs into a compact segmented control with adjacent borders, a dark selected segment, reserved checkmark space, and visible inset focus.
- Kept primary navigation's selected background exclusive to the current page rather than applying it to hovered links.

## 1.5.0 — 2026-12-06

- Added secondary tabs with a compact hierarchy, wrapping navigation, and a distinct active indicator.
- Supported ordinary route links with `aria-current="page"` and independent nested ARIA tab groups in the optional helper.
- Added interactive secondary-tab and secondary-navigation examples to the component manual.

## 1.4.0 — 2026-12-01

- Added responsive record tables with labeled fields, grouped row actions, and native column headings at every width.
- Added collapsible section navigation and solid stacked app bars that share an outer height at fractional zoom.
- Added a notification region and a password visibility control. The bridge dashboard and component manual include working examples.

- Added self-referencing canonical and Open Graph URLs to every standalone page,
  a homepage `WebSite` identity linked to Marian Posăceanu's canonical Person
  identifier, and compact ecosystem navigation across the landing page, manual,
  and examples.
- Added a canonical 12-page XML sitemap and robots declaration, with release
  validation that prevents drift between pages, metadata, navigation, and the
  sitemap.

## 1.3.1 — 2026-07-24

### Consolidation

- Restored the 1.0 typography, theme palette, rounded surface geometry, and full component-showcase landing page.
- Retained the 1.2 generated 59-glyph sign system, expanded components, responsive manual, examples, JavaScript behaviors, and release validation.
- Preserved the stronger fixed equipment-sign palette introduced after 1.0 while returning interface colors to the original visual direction.
- Kept the landing page deliberately curated while maintaining the manual and examples as Pages-ready framework HTML.

### Components and motion

- Added native popover menus, compound input groups, inline loading states, and spinner sizes.
- Added focused component custom properties for panels, cards, buttons, form controls, menus, dialogs, and loading indicators.
- Added a one-shot, mirrored signal-acquisition title cue with a static reduced-motion state.
- Expanded the manual with live component examples, a component-variable reference, richer typography specimens, and corrected light-specimen token contrast.
- Embedded the complete icon sprite in generated manual and example pages so Safari can render every glyph when the package is opened directly from disk.
- Replaced atmospheric gradients with flat surfaces, hard signal bands, and solid loading motion.
- Tightened the landing-page palette rail and bounded the vacuum-black swatch so every specified color remains visible.
- Added explicit creator attribution and a semantic author link across the public site and package metadata.
- Added a visible GitHub repository link to the homepage app bar on desktop and mobile.
- Built dependency-free, idiomatic Ruby tooling for generation, release packaging, and validation.
- Completed the spacing scale used by the manual and refined the creator attribution.
- Standardized the CARGO/19 CSS name across the package and simplified the manual header to a text-only brand.
- Added restrained live telemetry and interactive command feedback to the bridge dashboard example.
- Simplified the Cryogenic, High Radiation, Navigation, Biological, Intercom, Warning Beacon, and Location glyphs.
- Refined Navigation to a single directional pointer and linked the live dashboard directly from the tighter homepage hero.
- Expanded the bridge dashboard with dynamic power, uplink, environmental, advisory, tab, switch, progress, meter, and command-console components, and removed its header icon.
- Repaired mobile dismiss-control alignment, touch-target sizing, icon-button shrinkage, command-bar clipping, dialog actions, and contained horizontal scrollers after a full 320–430 px page audit.
- Preserved descendant pseudo selectors and quoted values in minified CSS, with semantic regression validation.
- Corrected automatic-theme controls to reflect system color preference and hardened tab and mobile-navigation keyboard behavior.
- Added CI that regenerates the release and rejects modified or untracked output.
- Added a minified, font-request-free core build for direct production use.
- Added repository metadata and reduced the npm package to runtime assets, source, icon exports, build tooling, and reference files.

## 1.2.0 — 2026-07-21

### Visual system

- Rebuilt the sign palette from one fixed seven-color specification and separated it from accessible interface-status colors.
- Tightened spacing, container behavior, app-bar geometry, panel density, form controls, tooltips, and responsive type sizing.
- Corrected the title reveal so the lockup remains legible throughout animation and resolves predictably.
- Removed hidden horizontal overflow at narrow documentation widths.

### Icons

- Replaced the mixed icon drawings with a generated construction pipeline.
- Standardized all glyphs on `viewBox="0 0 19 18"`.
- Rebuilt 39 framed equipment signs around one outer field and equipment plate.
- Added 20 consistent interface glyphs.
- Added individual light and dark exports, richer catalog metadata, categories, search terms, and fixed counts.

### Documentation

- Rebuilt the landing page, manual, component reference, icon catalog, typography guide, token guide, accessibility notes, attribution, changelog, and examples using CARGO/19 CSS classes only.
- Added one responsive documentation shell with numbered desktop navigation and a mobile disclosure menu.
- Added live component specimens, icon filtering, copy controls, theme persistence, and responsive examples.
- Removed page-local style blocks from all generated documentation.

### Tooling and packaging

- Added generated metadata and release checksums.
- Added structural validation for HTML, SVG, CSS, JavaScript, local links, icon counts, and prohibited font binaries.
- Added a one-command release pipeline.

## 1.0.0 — 2026-07-21

- Initial release.
- Two visual themes, eight cascade layers, and a documented token system.
- Core UI components, data displays, terminal treatment, optional behavior helpers, and an initial SVG catalog.
