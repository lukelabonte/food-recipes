# Food Recipes — Project Context

## What This Is

A family recipe collection hosted on GitHub Pages. Each recipe is a styled HTML page with gram weights, nutrition data, and substitution suggestions.

- **Live site:** https://copyandpastry.com/
- **Repo:** https://github.com/lukelabonte/food-recipes

## Architecture

```
food-recipes/
├── index.html                      # AUTO-GENERATED — do not edit manually
├── shopping-list.html              # Shopping list page (ingredient merge + checklist)
├── upload.html                     # Recipe upload form (passphrase auth)
├── request-access.html             # Request a passphrase to contribute
├── admin.html                      # Admin dashboard (auth-gated, manages requests + users)
├── assets/                         # Site resources (not pages)
│   ├── style.css                   # Shared stylesheet for all pages
│   ├── recipe.js                   # Pill bar nav + substitution toggle + servings scaling + step tracking
│   ├── search.js                   # Fuse.js search + time filter + shopping list selection + upload button
│   ├── shopping-list.js            # Ingredient parser, smart merge, store sections, checklist UI
│   ├── recipes.json                # AUTO-GENERATED — do not edit manually
│   ├── thumbnails/                 # AUTO-GENERATED — OG preview images
│   ├── fonts/                      # Bundled Inter font (deterministic thumbnail rendering)
│   └── photos/                     # Recipe photos (per-recipe directories)
│       └── <slug>/                 # photo.webp + prompt.txt + optional source-N.ext
├── scripts/                        # Build scripts (not served by GitHub Pages)
│   ├── generate_search_index.py    # Generates assets/recipes.json from recipe HTML files
│   ├── generate_index.py           # Generates index.html from recipes.json + git dates
│   ├── generate_thumbnails.py      # Generates assets/thumbnails/ from recipe HTML files
│   └── generate_photos.py          # Generates recipe photos via Cloudflare Workers AI
├── worker/                         # Cloudflare Worker for recipe upload processing
│   ├── src/                        # Worker source (router, auth, extract, template, github, admin)
│   ├── wrangler.toml               # Worker config
│   └── package.json
├── docs/                           # Non-site documentation
│   └── claude-web-instructions.md  # Claude Web "Recipe Converter" prompt
├── CLAUDE.md                       # This file
├── README.md                       # Public-facing repo readme
├── .mcp.json                       # Cloudflare MCP config (gitignored)
├── .github/workflows/deploy.yml    # Deploy: Worker to Cloudflare, then generates photos + search index + index page + thumbnails, deploys to Pages
└── <category>/                     # Recipe HTML files organized by category
    └── <recipe-name>.html
```

## Key Rules

- **`assets/recipes.json` is auto-generated.** The deploy workflow runs `scripts/generate_search_index.py` on every push to main, commits the result, then deploys to Pages. Never edit `recipes.json` by hand.
- **`index.html` is auto-generated.** The deploy workflow runs `scripts/generate_index.py` (after `generate_search_index.py`) to build the index page from `recipes.json` and git commit dates. Never edit `index.html` by hand.
- **Recipe HTML files are the source of truth.** All searchable data is parsed from the HTML.
- **Shared CSS in `assets/style.css`.** Recipe pages link to `../assets/style.css`.
- **`docs/claude-web-instructions.md` is the Claude Web prompt.** When changes affect how recipes are generated (HTML structure, class names, conventions), update this file too. It's designed to be copy-pasted into the Claude Web "Recipe Converter" project.
- **`worker/src/template.js` is the upload pipeline's HTML template.** When recipe structure changes, update both this and `docs/claude-web-instructions.md` — they must produce identical HTML.
- **Point docs at the code that sets a model, not the model's name.** In this file and the READMEs, write "model set in `worker/src/extract.js`" rather than a version, so the docs stay accurate when the model changes.

## Recipe HTML Template

Every recipe page follows this structure:

1. Nav bar: back link + print button
2. Header card: title + hero photo (`.recipe-hero`) + subtitle + optional attribution (`.header-card`)
3. Pill bar: `<nav class="recipe-nav">` — sticky section nav with anchor pills to each card section
4. Overview card: prep, cook, total time, servings, cooking method (`.meta-list`)
5. Ingredients card: bulleted list with gram weights (`.ingredient-list`), some with tappable substitutions via `data-subs` + `.sub-list`
6. Steps card: numbered steps (`.steps-card ol`)
7. Tips card (optional): `.tips-card`
8. Nutrition card: `.nutrition-list`
9. Weight card: `.weight-card`
10. Attribution: `<p class="recipe-attribution">` (source link relocated to header by `recipe.js`; contributor moved to page footer by `theme.js`)
11. Page footer: back link + contributor + theme toggle (built by `theme.js`)

## Category Emoji Map

| Emoji | Directory |
|-------|-----------|
| 🍢 | appetizers |
| 🥤 | beverages |
| 🍳 | breakfast |
| 🍰 | desserts |
| 🍽️ | main-dishes |
| 🥗 | salads |
| 🫙 | sauces-and-dressings |
| 🥘 | side-dishes |
| 🍿 | snacks |
| 🍲 | soups-and-stews |

## Search

The index page has a fuzzy search bar powered by Fuse.js (loaded from CDN). The search logic lives in `assets/search.js`. It reads `assets/recipes.json` and filters recipe cards in real time.

`scripts/generate_index.py` produces `index.html` with these required elements (also needed if modifying the template):

- `<script src="https://cdn.jsdelivr.net/npm/fuse.js@7.1.0/dist/fuse.min.js" defer>` in `<head>`
- `<script src="assets/search.js" defer>` in `<head>`
- `.search-wrapper` div inside `.header-card`
- `<div id="default-content">` wrapper around all category sections
- `<div id="search-results">` and `<div id="no-results">` after `#default-content`

## Time Filter

The index page has a time range slider below the search bar. It filters recipe cards by total cooking time.

- `assets/search.js` builds the slider UI from `assets/recipes.json` data at load time — no HTML changes needed
- Dynamic range computed from actual recipe times (min to max)
- Starts at max position (all recipes shown)
- Combines with text search — both filters apply simultaneously
- Filters cards in place within categories; hides empty categories
- `scripts/generate_search_index.py` provides the `timeMinutes` numeric field in `assets/recipes.json`
- Hidden when printing

## Shopping List

Users build a shopping list by adding recipes from the index page or individual recipe pages. The combined ingredient list lives on a dedicated page (`shopping-list.html`).

**Index page (per-card cart toggles):**
- Each recipe card has a small cart button (`.card-cart-btn`) between the content and chevron
- Tapping the button toggles the recipe in/out of the shopping list (no selection mode — each card is independent)
- Active state uses a filled accent background (`color: #fff; background: var(--color-accent)`) for clear visibility in both themes
- Cards with the same URL (e.g., "Recently Added" + category) stay in sync
- An inline cart+count link (`.shopping-link`) appears in the header card when ≥1 recipe is in the list; positioned top-right
- `assets/search.js` manages cart toggles, the shopping link, and localStorage writes

**Recipe pages (cart toggle + count link):**
- A cart toggle button (`.shopping-list-btn`) in the `.nav-bar` next to the print button, wrapped in `.nav-bar-actions` — adds/removes the current recipe with toast notifications
- Active state matches index cards (filled accent background)
- A count link (`.shopping-list-count-link`) appears after the cart button showing total recipes in list; links to the shopping list page
- `assets/recipe.js` manages the toggle button, count link, and localStorage writes

**Shopping list page:**
- `assets/shopping-list.js` parses freeform ingredient strings, merges duplicates by name + unit, and categorizes by store section
- Selected recipes stored in `localStorage['shopping-list-recipes']`; checked-off items in `localStorage['shopping-list-checked']`
- Smart merge: same ingredient + same unit → summed quantities with source recipe attribution
- ~8 store sections via keyword matching: Produce, Meat & Seafood, Dairy & Eggs, Baking, Spices & Seasonings, Canned & Jarred, Pasta & Grains, Other
- Each section has a "Check All" / "Uncheck All" toggle; rows are tappable (label wraps checkbox)
- Fully-checked sections automatically sink to the bottom and dim (`.section-completed` at opacity 0.6); unchecking an item restores the section to its original position
- Recipe pills show recipe name + X remove button; clicking X removes the recipe and re-renders the page; removing the last recipe shows empty state
- `renderPage()` function re-reads localStorage and rebuilds the entire shopping list UI (called on X click and initial load)
- Prep instructions (cut, chopped, soaked, etc.) are stripped for shopping-friendly display
- Quantity parsing and fraction display reuse patterns from `assets/recipe.js` (duplicated, not shared — separate pages)
- Checklist state persists across browser sessions (designed for use at the store)
- Hidden when printing (cart buttons, shopping link, count link, X buttons); shopping list page is print-friendly

## Substitutions

Some ingredients have tappable substitution suggestions that expand inline. The data is baked into the HTML by Claude Web at generation time. Multiple substitutions can be open simultaneously (each toggles independently).

Markup: `<li data-subs>` on the ingredient, with a `<ul class="sub-list" hidden>` containing substitution `<li>` items. Each sub has `.sub-name` (substitute + ratio) and `.sub-note` (context/calorie note). The `hidden` attribute is a no-JS fallback — `assets/recipe.js` removes it and CSS `max-height` handles visibility/animation.

Rules for generating substitutions:
- Only offer substitutions that preserve the dish's character
- Never substitute core identity ingredients (primary protein, defining flavor)
- Always include ratio/amount
- Add context notes for flavor, texture, or calorie differences
- Use directional calorie language ("lower calorie", "higher calorie") — no exact numbers
- If no high-confidence substitution exists, don't add `data-subs`

## Section Navigation

Recipe pages have a sticky pill bar (`<nav class="recipe-nav">`) placed after the header card. It contains anchor links to each card section via `id` attributes.

- `assets/recipe.js` handles smooth-scroll, active pill highlighting (scroll-position-based), and auto-scroll to keep the active pill visible on mobile
- Frosted-glass backdrop blur on the sticky bar
- Dynamic bottom padding so the last section can always scroll to the nav position
- Pills are included only for sections that exist: always Ingredients and Steps; Tips, Nutrition, Weight if present
- Respects `prefers-reduced-motion` (disables smooth scroll and CSS transitions)
- Hides when printing

## Servings Scaling

Recipe pages have a servings stepper (`[−] N [+]`) inside the ingredients card, below the `<h2>Ingredients</h2>` heading. It lets users scale ingredient quantities, gram weights, and weight estimates by adjusting the desired serving count.

- `assets/recipe.js` builds the stepper UI programmatically at load time — no HTML template changes needed
- Original values are stored in `data-*` attributes; scaling always computes from originals to avoid drift
- Ingredient quantities format as friendly fractions (½, ¼) when possible
- Per-serving nutrition values are unchanged; a note appears when batch is scaled
- Weight estimates (Uncooked, Cooked) scale proportionally; Per Serving stays the same
- Items without a leading quantity (e.g., "Salt to taste") are skipped
- Range quantities (e.g., "7–10 stalks") scale both endpoints
- Stepper is hidden in print; a "Scaled: N servings" note prints instead

## Step Tracking

Recipe pages let users tap steps to track their progress while cooking.

- `assets/recipe.js` adds click handlers to `.steps-card ol > li` elements at load time — no HTML changes needed
- Tapping a step marks it as active (`.step-active` — warm brown highlight)
- All previous steps are dimmed (`.step-done` — opacity: 0.4)
- Tapping a dimmed step makes it the new active step
- Tapping the active step clears all tracking state
- Respects `prefers-reduced-motion` (disables transitions)
- Print styles reset all step states to normal appearance

## Wake Lock

Recipe pages automatically keep the device screen on so it doesn't dim or lock while cooking.

- `assets/recipe.js` uses the Screen Wake Lock API (`navigator.wakeLock.request('screen')`) on page load — no HTML changes needed
- Progressive enhancement: silently does nothing on unsupported browsers (Firefox, older Safari < 16.4)
- Shows a brief toast ("🔒 Screen stays on") on first activation, auto-dismisses after 1.5s (same pattern as theme toggle toast)
- Browser automatically releases the lock when the tab becomes hidden; a `visibilitychange` listener re-acquires it when the user returns (no repeat toast)
- Gracefully handles rejection (battery saver mode, low battery, permissions)
- Respects `prefers-reduced-motion` (skips toast fade animation)

## Attribution

Recipe attribution uses `<p class="recipe-attribution">` at the bottom of the HTML (before the back link). Two scripts process it at load time:

1. `assets/recipe.js` (runs first): If a source link `<a>` or linkless source `<span class="source-name">` exists, moves "Adapted from X" to the header card (linked or plain text) and strips the source parts from the attribution, leaving only the `.contributor` span. For contributor-only recipes, does nothing.
2. `assets/theme.js` (runs second): Moves the `.contributor` text into the `.page-footer` row (centered) and removes the `.recipe-attribution` element.

Four HTML scenarios:
- **Source (linked) + contributor:** `<p class="recipe-attribution">Source: <a href="..." target="_blank" rel="noopener">Site Name</a><span class="contributor"> · By Name</span></p>`
- **Source (no link) + contributor:** `<p class="recipe-attribution">Source: <span class="source-name">TikTok</span><span class="contributor"> · By Name</span></p>`
- **Contributor only:** `<p class="recipe-attribution"><span class="contributor">By Name</span></p>`
- **No attribution:** omit the element entirely

Rules:
- Always use `class="recipe-attribution"` (not `class="source-footer"` or `class="source"`)
- Source links use just the site name, no author names
- The `.contributor` span shows who the recipe belongs to ("By Eileen", "By Kari", etc.)
- `scripts/generate_search_index.py` parses `.contributor` into the `addedBy` field in `assets/recipes.json`
- `assets/search.js` displays contributors on index page cards (right-aligned) and includes `addedBy` in Fuse.js search keys

## Photos

Every recipe has a hero photo on its recipe page and a thumbnail on index cards.

- **Storage:** `assets/photos/<slug>/photo.webp` — directory per recipe, named by HTML filename (without category prefix)
- **Directory contents:** `photo.webp` (generated/final), `prompt.txt` (AI visual description), optional `source-N.ext` (submitted source images), optional `reference.png` (explicit human-reviewed food crop)
- **Photo assets created by both pipelines:** The Worker upload pipeline (`worker/src/extract.js` generates `photoPrompt`, `worker/src/github.js` commits `prompt.txt` + source image in the PR) and the Claude Web pipeline (`docs/claude-web-instructions.md` instructs manual creation of `prompt.txt` + source images). Both ensure `prompt.txt` exists before deploy generates the photo.
- **Recipe page:** `<img class="recipe-hero" width="800" height="600">` inside `.header-card`, between `<h1>` and `.subtitle`. Include `width`/`height` to prevent CLS. Always present on all recipes.
- **Index page:** `scripts/generate_index.py` adds `<img class="recipe-card-photo">` inside each card when `hasPhoto` is true in `recipes.json`. Photo appears as a small thumbnail on the left side of the card.
- **OG thumbnails:** `scripts/generate_thumbnails.py` uses a split layout (photo left, text right) when available
- **Generation:** `scripts/generate_photos.py` auto-discovers recipes and generates photos via Cloudflare Workers AI, using the model in its `MODEL` constant. Uses the trimmed visual description from `prompt.txt` once with fixed photography style, without adding the title/subtitle again; missing or blank prompts retain the title/subtitle-derived fallback. Runs during deploy via `CLOUDFLARE_API_TOKEN` secret. Only processes recipes missing `photo.webp` (use `--force` to regenerate).
- **Reference opt-in:** Ordinary `source-*` files are never automatically selected or uploaded. Only a separately human-reviewed `reference.png` opts into binary image conditioning. Follow `docs/claude-web-instructions.md` (reference.png) for the finished-food crop/privacy review and PNG limits. The generator validates and strips metadata before upload; invalid opt-ins fail without an AI request or text-only fallback. Reference requests use the same prompt/style and model endpoint with 1024x1024 and seed 2718. Text-only defaults, existing-photo skipping, and no-request/no-token dry-run stay unchanged. Seeds don't guarantee identical pixels; the one-input-tile estimate isn't verified billing or a guaranteed invoice cost. Adding a crop doesn't authorize generation or photo replacement.
- **Format:** WebP only, 800x600px (4:3), ~35-90KB
- **Print:** Hero photo and index card thumbnails hidden

## Thumbnails (Link Previews)

Each page has `og:image`, `og:image:width`, `og:image:height`, and `og:url` meta tags for rich link previews in iMessage, Slack, Discord, etc.

- **`assets/thumbnails/` is auto-generated.** The deploy workflow runs `scripts/generate_thumbnails.py` on every push, commits the results, then deploys.
- Images are 1200x630 PNGs with category-colored accent bar, title, subtitle, metadata, and contributor name.
- `og:image` URLs must be **absolute** (e.g., `https://copyandpastry.com/assets/thumbnails/recipe-name.png`).
- New recipes need `og:image`, `og:image:width`, `og:image:height`, and `og:url` meta tags in `<head>`.

## Upload Feature

Trusted contributors can submit recipes via `upload.html`. A Cloudflare Worker processes submissions.

- **Upload button:** `assets/search.js` injects a circle button (`.upload-toggle`) in the top-left of the index header card, linking to `upload.html`.
- **Auth:** Per-person passphrases stored in Cloudflare KV. Passphrase = identity (maps to display name).
- **Pipeline:** Form submit → Worker authenticates → Claude extracts structured JSON (model set in `worker/src/extract.js`) → `worker/src/template.js` renders HTML → Worker creates GitHub PR
- **Admin:** REST endpoints on the Worker for managing users and access requests (protected by admin secret)
- **Form fields:** passphrase, recipe text, optional URL, optional image, optional notes, optional "recipe from" override
- **Image optimization:** `assets/image-optimizer.js` prepares oversized static images only when the contributor clicks Optimize image. Extraction and `source-1.*` use the optimized copy; the original stays on the contributor's device. Keep the server-side size check and the separate `reference.png` review policy. See `worker/README.md` for limits and browser validation.
- **Request access:** Separate page (`request-access.html`) for anyone to request a passphrase. Linked from `upload.html`.
- **Worker source:** `worker/src/` — router, auth, extract, template, github, admin modules
- **Secrets:** `ANTHROPIC_API_KEY`, `GITHUB_TOKEN`, `ADMIN_SECRET` (set via `wrangler secret put`)

## Admin Page

`admin.html` provides a mobile-first dashboard for managing access requests and users, replacing curl-based admin workflows.

- **Auth:** Password form stores admin secret in `sessionStorage` (clears on tab close). On load, tests secret with `GET /admin/requests` — shows dashboard on success, clears and shows auth gate on 403.
- **Access Requests:** Always-visible section. Each card shows name, email, message, relative date. Approve shows inline passphrase input — admin picks the passphrase, then `POST /admin/users` creates user (sends welcome email with passphrase) and `DELETE /admin/requests/:id` removes the request. Dismiss deletes request only. Cards fade out after action.
- **Users:** Collapsible `<details>` section (closed by default). Each card shows display name, passphrase (monospace), date. Copy button uses `navigator.clipboard` with `prompt()` fallback. Change button shows inline input for new passphrase via `PUT /admin/users/:passphrase`. Remove shows inline confirmation before `DELETE /admin/users/:passphrase`.
- **Security:** Page is public on GitHub Pages but all data requires `X-Admin-Secret` header. `<meta name="robots" content="noindex, nofollow">` prevents search indexing. No OG tags. `sessionStorage` never persists beyond the tab.
- **No build dependencies:** Self-contained HTML with inline CSS and JS. Uses `assets/style.css` for base card/link styles only.

## Color System

All colors are managed through CSS custom properties (design tokens) defined in `assets/style.css` at the `:root` level. Dark mode is automatic via `@media (prefers-color-scheme: dark)`.

### Token inventory

**Themed tokens (13)** — change between light/dark:
`--color-bg`, `--color-surface`, `--color-surface-alt`, `--color-text`, `--color-text-muted`, `--color-accent`, `--color-accent-hover`, `--color-accent-bg`, `--color-border`, `--color-shadow`, `--color-accent-focus`, `--color-success`, `--color-error`

**Fixed tokens (4)** — same in both modes:
`--color-macro-calories`, `--color-macro-protein`, `--color-macro-fat`, `--color-macro-carbs`

### Rules
- **Never hardcode colors** in CSS or inline styles — always use `var(--color-*)` tokens
- **Print forces light mode** via `@media print { :root { ... } }` so printed pages are always light
- **Status backgrounds** (success/error) are hardcoded light/dark pairs in the dark mode media query (not separate tokens)
- **Weight card** has its own blue-tinted palette handled with inline dark overrides (not tokens)
- **SVG icons** in data URIs use `mask-image` + `background-color: var(--color-*)` instead of embedded `stroke` colors
- HTML pages with inline `<style>` blocks (`admin.html`, `upload.html`, `request-access.html`) use the same tokens — they inherit from `assets/style.css`

## Theme Toggle

A sun/moon icon in the page footer toggles between Light and Dark themes.

- `assets/theme.js` injects a `.page-footer` row at the bottom of every page with the theme toggle button
- **Recipe pages:** 3-column grid footer — back link (left), contributor name (center), theme icon (right)
- **Non-recipe pages:** right-aligned theme icon only (`.page-footer-end`)
- Icon swaps between sun (shown in dark mode → tap to go light) and moon (shown in light mode → tap to go dark)
- Simple light/dark toggle — no "system" option. If nothing saved in `localStorage`, defaults to OS preference
- `recipe.js` preserves the `.contributor` span when relocating source links to the header (theme.js runs second and moves it into the footer)
- Toast notification shows mode name + emoji on each toggle
- CSS uses `html[data-theme="light"]` and `html[data-theme="dark"]` attribute overrides in `assets/style.css` (specificity 0,1,1 beats `:root` media query 0,1,0)
- Choice persists via `localStorage('theme')`; removing the key returns to OS preference
- Icon updates automatically when OS preference changes (via `matchMedia` listener)
- Component-level dark overrides (`.recipe-nav`, `.weight-card`, `.weight-list li`, `.status-success`, `.status-error`) are mirrored for both `html[data-theme]` selectors
- Print always forces light mode regardless of theme override; `.page-footer` hidden in print
- Respects `prefers-reduced-motion` (skips toast fade animation)

## Change Impact Checklist

Recipe HTML files are parsed by multiple systems. When making changes, verify these downstream effects:

| When you change... | Also check... |
|---------------------|---------------|
| HTML label text (e.g., `<strong>` in meta-list) | `scripts/generate_search_index.py` and `scripts/generate_thumbnails.py` parsers match the new labels |
| CSS for screen layout | `@media print` block in `assets/style.css` — print styles may need parallel updates |
| Recipe template structure (new/removed sections) | `assets/recipe.js` (pill bar, substitution toggles), `worker/src/template.js`, all existing recipe HTML files for consistency |
| Adding a new recipe (manual) | Add `og:image`/`og:url` meta tags; create `assets/photos/<slug>/prompt.txt` + save source images; `index.html` and photos update automatically on deploy |
| Adding a new recipe (upload) | Worker handles everything — PR adds the HTML file + `prompt.txt` + source image; `index.html` and photos update automatically on deploy |
| Adding a new category | Category Emoji Map above, `CATEGORY_EMOJI` in `scripts/generate_index.py`, `CATEGORY_ACCENTS` in `scripts/generate_thumbnails.py`, `CATEGORY_EMOJI` in `worker/src/template.js` |
| `index.html` structure | `scripts/generate_index.py` template, `assets/search.js` selectors (see Search section) |
| Substitution markup | `assets/recipe.js` toggle logic, `worker/src/template.js`, print CSS `.sub-list` rules |
| Attribution markup | `assets/recipe.js` relocation logic, must use `class="recipe-attribution"` |
| Contributor markup | `scripts/generate_search_index.py` parser, `assets/search.js` card display, `scripts/generate_thumbnails.py` |
| Time-related fields | `scripts/generate_search_index.py` (`timeMinutes`), `assets/search.js` filter logic |
| Ingredient data in `assets/recipes.json` | `assets/shopping-list.js` parser, `assets/search.js` card selectors |
| Quantity parsing (fractions) | `assets/recipe.js` and `assets/shopping-list.js` both have copies of `parseLeadingQty` / `formatQty` |
| Step tracking CSS (`.step-active`, `.step-done`) | `assets/recipe.js` step tracking IIFE, print styles, reduced-motion overrides |
| Any recipe HTML convention | `docs/claude-web-instructions.md` AND `worker/src/template.js` — keep in sync so both pipelines generate correct markup |
| Admin API endpoints (worker) | `admin.html` API calls — endpoint paths, request/response shapes, header names |
| Color tokens (`assets/style.css` `:root`) | All pages (inherit tokens), `admin.html` / `upload.html` / `request-access.html` inline styles, dark mode media query, `html[data-theme]` overrides |
| Shopping list localStorage keys | `assets/search.js` (per-card cart toggles), `assets/shopping-list.js` (rendering), `assets/recipe.js` (cart toggle + count link) — all three read/write `shopping-list-recipes` |
| Recipe photos (`assets/photos/`) | `scripts/generate_photos.py` (generation), `scripts/generate_search_index.py` (`hasPhoto`/`photoUrl`), `scripts/generate_index.py` (card thumbnail), `scripts/generate_thumbnails.py` (split layout), `assets/style.css` (`.recipe-card-photo`, `.recipe-hero`), `assets/search.js` (`buildCard()` thumbnail), recipe HTML files (`<img class="recipe-hero">`), `worker/src/template.js`, `worker/src/extract.js` (`photoPrompt` schema), `worker/src/github.js` (multi-file PR), `worker/src/upload.js` (passes photo data), `docs/claude-web-instructions.md` (Photo Assets section) |
| Adding a new HTML page | Add `<script src="assets/theme.js" defer>` (or `../assets/theme.js` for recipe pages) in `<head>` |
