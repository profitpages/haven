# HAVEN & CO. — Step 0 design audit

**Source:** the three Canva pages, read from their underlying code (the Canva "codelets", saved in this folder). All colours, fonts, sizes, spacing and copy below come from that code, not from eyeballing screenshots.

- Homepage: `home.codelet.html`, copy in `home.json`
- Product page: `product.codelet.html`, copy in `product.json`
- Collection page: `collection.codelet.html`, copy in `collection.json`

Where the three pages disagree with each other, the conflict is flagged with a recommendation (⚠). Final decisions are in section 5.

---

## 1. Design tokens

### 1.1 Colours

Values are the exact hex codes used in the source. The three pages use near-identical inks and creams, so they are unified into one palette (⚠ 5.2).

| Token | Hex | Role | Seen as |
|---|---|---|---|
| `--ink` | `#292622` | Main text, primary button, dark sections | Home `#292622`, product `#292522`, collection `#292621` (unify) |
| `--ink-deep` | `#1e1c19` | Footer background (home) | Product and collection footers use `--ink` (⚠) |
| `--paper` | `#f5f1ea` | Page background | Home `#f5f1ea`, collection `#f6f1e9`; the product page uses `#fbfaf7` (⚠) |
| `--cream` | `#fbf9f4` | Raised surfaces: header when scrolled, drawers, popovers, chips | `#fbf9f4` / `#fbfaf7` / `#fcfaf6` |
| `--linen` | `#eee9e1` | Image stage behind products, highlight bands | `#eee9e1`, `#ebe4d8`, `#ebe4da` |
| `--sand` | `#e9e2d7` | Split-panel and editorial backgrounds | Home split `#e9e2d7`, testimonials `#ece6dd`, dimensions band `#e8dfd3`, collection editorial `#e7ded2` / `#d9d2c3`, "Complete the room" `#ebe3d7` |
| `--line` | `#d9d1c6` | Hairline borders, dividers | `#d9d0c3`, `#ded8cf`, `#d9d1c6` |
| `--muted` | `#746d65` | Secondary text, categories, ratings | `#746d65`, `#756f67`, `#706a62` |
| `--body-soft` | `#5f5952` | Long-form body text on light backgrounds | `#5f584f`, `#5f5952`, `#514b43` |
| `--brown` | `#5d4939` | **Accent:** primary hover, checkout button, filled wishlist heart, collection announcement bar | Product hover `#6c5544`, collection `#5d4939`, home `#765f4f` |
| `--espresso` | `#3b332d` | Craftsmanship panel (product page) | |
| `--olive` | `#6f725c` | Secondary accent: "New" badge, eyebrows on collection pages, collection newsletter band, focus ring | `#697064` / `#6f725c` / `#758067` |
| `--gold` | `#916f45` | Rating stars (product page) | Home stars inherit text colour |
| `--on-dark` | `#f9f5ed` | Text on dark backgrounds | `#f9f5ed`, `#f5f0e7`, `#eee8df` |
| `--on-dark-muted` | `#cfc7bd` | Footer links | `#cfc6bb`, `#cfc7bd`, `#d9d1c6` |
| Overlay | `rgba(24,22,18,.64)` to `rgba(24,22,18,.14)` | Left-to-right gradient over hero and banner photos | Product page: `rgba(25,21,18,.62)` to `.05` |
| Card overlay | `transparent 40%` to `rgba(18,16,13,.7)` | Bottom fade on room and style tiles | |

**Contrast (WCAG AA, measured):**

| Pair | Ratio | Result |
|---|---|---|
| `--muted #746d65` on paper | 4.53:1 | Passes, only just |
| `--muted` on sand `#e9e2d7` | 3.96:1 | **Fails.** Use `--body-soft` for text on sand bands |
| Olive `#6f725c` on paper | 4.40:1 | **Fails.** Darken to `#626553` (5.32:1) for text (⚠ 5.5) |
| White on olive | 4.96:1 | Passes (newsletter band, badges) |
| Brown `#5d4939` on paper | 7.53:1 | Passes |
| Gold stars `#916f45` on cream / linen | 4.41:1 / 3.91:1 | Passes as graphics (3:1). The rating number beside the stars uses text colour |
| Footer links `#cfc7bd` on `#1e1c19` | 10.2:1 | Passes |

### 1.2 Typography

| Role | Family | Weight | Desktop | Mobile | Line height | Tracking | Case |
|---|---|---|---|---|---|---|---|
| Hero H1 | Fraunces | 400 | `clamp(42px, 6vw, 85px)` | 45px | .98 | -.05em | Uppercase (as typed in Canva) |
| Section H2 | Fraunces | 400 | `clamp(31px, 4vw, 53px)` | 31px | 1.05 | -.045em | Uppercase |
| Split / banner H2 | Fraunces | 400 | `clamp(34px, 5vw, 65–70px)` | 34–38px | 1 | -.05em | Uppercase |
| Product H1 | Fraunces | 400 | `clamp(2.35rem, 4vw, 4.4rem)` (38–70px) | 38px | .98 | 0 | Title case |
| Product-page H2s | Fraunces | 400 | 48px (`text-5xl`) | 36px | 1.1 | 0 | Mixed: uppercase for "COMPLETE THE LOOK", sentence case for "Details, made simple." |
| Collection H1 | Fraunces | 400 | 60px | 48px | 1 | 0 | Uppercase |
| Card title | ⚠ Home: DM Sans 600 15px. Product page and collection: Fraunces 20px / 16px | | | 13px | 1.3 | 0 | Title case |
| Quote | Fraunces | 400 | 22–24px | 20px | 1.35 | 0 | Sentence case |
| Wordmark | DM Sans 600 (home) / Fraunces (product, collection) ⚠ | | 22–23px | 16px | 1 | .1–.16em | Uppercase |
| Body | ⚠ DM Sans (home, product) / Work Sans (collection) | 400 | 14–16px | 14–15px | 1.6–1.75 | 0 | |
| Eyebrow | Body font | 600 | 10px | 10px | — | .18em | Uppercase |
| Nav / footer links | Body font | 400–500 | 11px | — | — | .1em | Uppercase (nav), as typed (footer) |
| Buttons | Body font | 700 | 10–11px | 9–10px | — | .13–.14em | Uppercase |
| Badge | Body font | 600 | 9px | 9px | — | .1–.13em | Uppercase |
| Announcement | Body font | 400 | 10px | 8px (raise to 10px for legibility, ⚠ 5.5) | — | .14–.15em | Uppercase |

### 1.3 Spacing, grid and layout

- **Container:** max widths of 1420 (home), 1380 (product) and 1440 (collection) are unified to **1420px**. Gutters are 32px on desktop and 18px on mobile; the collection uses `clamp(18px, 4vw, 64px)`.
- **Section padding:** 108px on desktop and 72px on mobile (home). The product page uses `clamp(4rem, 8vw, 8rem)`, which works out the same.
- **Spacing scale (from the source):** 4 · 8 · 12 · 14 · 16 · 20 · 24 · 28 · 32 · 42 · 56 · 72 · 88 · 108.
- **Section header:** centred, max 600px wide, 42px below. The product and collection pages also use left-aligned headers with an eyebrow.
- **Grids:**
  - Product grid: 4 columns with a 20px gap on desktop, 2 columns with a 14px gap on mobile. The collection page has a 2/3/4-column toggle.
  - Room and style tiles: 4 columns with a 14px gap; on mobile they become a horizontal swipe row at 78% width.
  - Testimonials: 3 columns with a 50px gap. Social: an asymmetric 3-column grid, 1.1 / .9 / .9, two rows of 220px.
  - Footer: 1.4fr plus 4 columns.
- **Fixed heights from the design:**
  - Room tile 480px (420px mobile); split image 600px.
  - Banners 650px (530px mobile); promo 500px.
  - Shop-the-look scene 640px (480px mobile); hero `82vh` (630px mobile).
  - These become min-heights with aspect ratios so they never cause layout shift.

### 1.4 Radius, borders, shadows

- **Radius:** 0 everywhere. Buttons, cards, inputs, drawers and images are all square. The only circles are swatches, hotspots and the wishlist heart on the homepage. The heart is square on the product page and collection page (⚠ 5.4).
- **Borders:** 1px `--line` hairlines for dividers, trust strips, accordions, inputs and size pills. Card borders appear only on the collection toolbar buttons.
- **Shadows:**
  - Header when scrolled: `0 3px 18px rgba(60,45,30,.07)`
  - Popover: `0 10px 26px rgba(33,27,20,.19)`
  - Hotspot: `0 3px 12px rgba(0,0,0,.25)`
  - Drawer: `-10px 0 30px rgba(0,0,0,.12)`

---

## 2. Section inventory

### 2.1 Homepage (in Canva order)

| # | Section | Content | Layout | Behaviour |
|---|---|---|---|---|
| 1 | Announcement bar | "FREE SHIPPING ON ORDERS OVER $150 • EASY 30-DAY RETURNS • DESIGNED FOR BETTER LIVING" | Ink band, 10px tracked caps | Static (the theme will add rotating messages as an option) |
| 2 | Header | Nav: Shop · Furniture · Decor · Lighting · Collections. Wordmark centred. Icons: search, account, wishlist with count, cart with count | 3-column grid, 88px tall (66px mobile). Translucent paper with blur | Sticky. Border and solid background appear on scroll. Mobile menu drawer from the left. Search overlay with suggestion chips |
| 3 | Hero | Eyebrow "Designed for better living", H1 "MAKE SPACE FOR BEAUTIFUL LIVING", copy, two buttons (solid ivory, ghost) | Full-bleed photo, content bottom-left (max 650px), left-to-right dark gradient | Static |
| 4 | Trust strip | Free shipping · Easy returns · Quality craft · Secure checkout (icon, caps title, line) | 4 columns with hairline dividers (2 × 2 on mobile) | — |
| 5 | Shop by room | Living room · Bedroom · Dining · Home office (photo, serif title, line, "EXPLORE →") | 4 tall tiles, 480px; mobile swipe row | Image zoom on hover |
| 6 | Best sellers | 4 products: image, heart, badge (SALE), name, category, rating, price with compare-at, QUICK ADD (outline, fills on hover). Link "SHOP ALL BEST SELLERS →" | Centred header, 4-column grid | Heart toggles, quick add, image zoom |
| 7 | The art of slow living | Eyebrow, H2, copy, button | Split: photo 1.1fr and sand panel .9fr, 600px | — |
| 8 | New arrivals | 4 products with a NEW badge, no rating or category | As best sellers | — |
| 9 | The natural collection | Eyebrow, H2, copy, button over a photo | Full-bleed banner, 650px, content left | — |
| 10 | Find your style | Minimal · Organic · Modern · Timeless tiles (title, line) | 4 tiles, same as rooms | Zoom |
| 11 | Shop the look | Scene image with 4 hotspots, each opening a popover with product, price and ADD TO CART. Copy on the right: eyebrow, H2, text, button | 1.15fr / .85fr | Hotspot click opens a popover; add to cart |
| 12 | Small details. Big difference. | H2, copy, button over a photo | Full-bleed promo, 500px | — |
| 13 | Made for real homes (testimonials) | 3 quotes: stars, serif quote, name with "VERIFIED BUYER" | Sand band, 3 columns, hairline above each quote | — |
| 14 | Home, your way (social) | 6 photos, asymmetric grid. Link "@HAVENANDCO · FOLLOW ALONG →" | 3 columns × 2 rows, first photo spans 2 rows | — |
| 15 | Newsletter | "MAKE YOUR HOME A LITTLE MORE BEAUTIFUL.", copy, email field and JOIN US | Ink band, centred | Success message |
| 16 | Footer | Wordmark and statement. Columns: Shop · Rooms · About · Help. Bottom row: copyright, social, country/currency, payment icons, policy links | Deep ink, 1.4fr plus 4 columns | — |

**Brief items not in the Canva homepage:**
- Mega menu with room images, predictive search results, "materials & craftsmanship", journal grid.
- Of these, "The art of slow living" covers the brand story; the rest are ⚠ 5.6.

### 2.2 Product page (in Canva order)

| # | Section | Content | Behaviour |
|---|---|---|---|
| 1 | Breadcrumb | Home / Furniture / Chairs / Product | — |
| 2 | Main product, 1.18fr / .82fr | Gallery: 4:5 stage with "CLICK TO ZOOM" and 6 square thumbnails beneath (a swipe row on mobile). Info column (sticky at 88px): category eyebrow, H1, stars "4.9 (128 Reviews)", price, compare-at, "20% OFF" label, description, **Colour** swatches (31px circles, ring on the selected one), **Material** pills, **Size** pills (44px squares, ink when selected), quantity stepper (145 × 51px), ADD TO CART (ink, brown on hover), BUY IT NOW (outline), trust rows (Free shipping · Delivery "Estimated delivery: 3–7 business days" · Returns), "Secure checkout" with payment marks | Click to zoom (scale 1.55). Thumbnails switch the image. Variant pills and swatches. Quantity stepper |
| 3 | Why you'll love it | Eyebrow, H2, 5 icon features | Linen band, 5 columns (2 on tablet, 1 on mobile) |
| 4 | Details, made simple. | Left: eyebrow and H2. Right: accordions for Description · Materials & care · Dimensions · Shipping & delivery · Returns · Warranty | Accordions animate open (grid rows .3s) and the + rotates 45° |
| 5 | Details & dimensions | Eyebrow, H2, 2-column spec table (Overall · Seat height · Weight · Materials) beside a line drawing with H/W/D measurements | Sand band |
| 6 | Made to be felt | Photo plus espresso panel: eyebrow, H2, copy, underlined link | Split 50/50 |
| 7 | Designed for real life | Full-bleed lifestyle photo with H2 and copy | 720px (580px mobile) |
| 8 | Complete the look | Eyebrow, H2, link "SHOP THE LOOK", 4 product cards (serif title, price, outline quick add, square heart) | — |
| 9 | What our customers say | Left: stars, "4.9 out of 5", "Based on 128 reviews", WRITE A REVIEW. Right: 3 serif quotes | Linen band |
| 10 | Questions, answered (FAQ) | 5 accordions | — |
| 11 | You may also like | 4 product cards | Linen band |
| 12 | Create a home you love coming home to | Full-bleed CTA photo with H2, copy, underlined link | — |
| — | Sticky mobile bar | Price and ADD TO CART pinned to the bottom (mobile only) | Shown on mobile |

**Brief items not in the Canva product page** (⚠ 5.6):
- "View in your room" (AR)
- Free sample request
- Size guide drawer
- "Fits a space up to…" helper
- Bundle checkboxes for "Complete the look" (Canva shows separate quick-add buttons)
- White-glove / large-item note
- An actual estimated delivery date (Canva shows a fixed "3–7 business days")
- UGC strip, recently viewed

### 2.3 Collection page (in Canva order)

| # | Section | Content | Behaviour |
|---|---|---|---|
| 1 | Breadcrumb | Home / Furniture | — |
| 2 | Collection hero | Contained photo, 520px (430px mobile), with a frosted cream card at bottom-left: kicker "THE HAVEN COLLECTION", H1 "FURNITURE", intro, support line, underlined "SHOP THE COLLECTION" | Image zoom on hover |
| 3 | Category bar | All furniture · Sofas · Lounge chairs · Coffee tables · Dining tables · Side tables · Storage (11px caps, active one underlined) | Hairline top and bottom; horizontal scroll on mobile |
| 4 | Toolbar | "24 PRODUCTS" left. FILTER, SORT BY and a 2/3/4 grid toggle right (outline buttons) | Filter drawer from the right (Category, Price range, Material, Colour, Availability, APPLY FILTERS). Sort modal. Grid toggle (hidden on mobile) |
| 5 | Editorial tile | "The pieces that anchor a room": photo plus sand panel (kicker, H2, copy, link), above the grid | — |
| 6 | Product grid | 4 per row. Card: 4:4.75 image, NEW / "20% OFF" badge in olive, square heart top-right, QUICK ADD revealed over the image on hover (always visible on mobile), category caps, serif title, price and rating in a row | Quick add, heart, quick-view popup when the image or title is clicked |
| 7 | Mid-grid editorial | "Designed to live with" (mirrored split) between product rows | — |
| 8 | Product grid (continued) | 8 more cards | — |
| 9 | Complete the room | Sand band, kicker, H2, link, 4 small cards | — |
| 10 | A more considered way to furnish | Centred text band: kicker, H2, copy, link | — |
| 11 | Newsletter | Olive band, split: heading and copy on the left, email field with an underline and JOIN US on the right | — |
| 12 | Footer | Same as the homepage (text social links) | — |

---

## 3. Component inventory

- **Buttons** (square, uppercase, 700, 10–11px, tracking .13–.14em, 46–52px tall, 20–24px horizontal padding):
  - **Solid ink:** hover turns brown `#5d4939` (product page).
  - **Ivory on photos:** hover lifts 2px (homepage).
  - **Ghost on photos:** white border.
  - **Outline ink:** fills ink on hover (quick add).
  - **Outline line:** linen fill on hover (product page secondary).
  - **Underlined text link:** 11px caps with an underline offset of 8px. Collection version: the line grows from the left on hover.
  - **States:** hover, focus-visible (2px olive/brown outline, 3px offset), disabled at 45% opacity.
- **Product card:**
  - Variants: (a) home: details below the image, sans title, outline quick add; (b) product page: serif title, outline quick add; (c) collection: serif title, quick add over the image on hover. ⚠ 5.4
  - Shared parts: image stage `--linen`, hover image zoom (1.03–1.04, .5–.7s), badge top-left, heart top-right.
- **Badges:** cream background with ink text ("SALE", "NEW" on the homepage) or olive with white text (collection). 9px caps. "20% OFF" on the PDP is brown text with no background.
- **Swatches:** 31px circles with a 3px paper ring; the selected one gets an outer ink outline with a 3px offset.
- **Pills:** 44px minimum, 1px line border; selected is ink with white text.
- **Quantity stepper:** 145 × 51px, line border, − and + at 42px.
- **Form fields:** 1px border, transparent or cream background, 15–16px padding. The collection newsletter uses an underline-only field.
- **Accordions:** hairline top border, 11px caps 700 trigger, "+" that rotates 45°, `grid-template-rows` height transition .3s.
- **Hotspots:** 28px cream circles with a "+" and a shadow; scale 1.1 on hover; popover 185px wide.
- **Trust rows:** icon, caps title and muted line.
- **Drawers:** cart (right, 430px), mobile menu (left, 86% width), filter (right, 410px), search overlay (centred card), quick-view modal (collection), toast (bottom).
- **Icons:** Lucide line icons at 18–21px — menu, search, user, heart, bag, truck, rotate-ccw, hammer, shield-check, clock, sparkles, trees, armchair, infinity, heart-handshake, x, social.

---

## 4. Animation inventory (from the source)

| What | How | Timing |
|---|---|---|
| Header | Border and solid background (shadow on the collection page) once scrolled | .25s |
| Images in tiles, cards and the collection hero | `scale(1.03–1.045)` on hover | .5–.7s, ease |
| Buttons | Lift 2px (home) / background fill (product) | .2s |
| Collection quick add | Fade and rise 8px over the image on hover or focus | .25s |
| Nav and text links | Underline grows from 0 to 100% width | .25s |
| Product image zoom | `scale(1.55)` on click | .65s `cubic-bezier(.2,.8,.2,1)` |
| Accordions | Height via `grid-template-rows: 0fr → 1fr`; "+" rotates 45° | .3s / .25s |
| Drawers (cart, menu, filter) | Slide in with `translateX` | .35s `cubic-bezier(.2,.8,.2,1)` |
| Overlays and modals | Fade, plus rise 10px | .25s |
| Hotspots | Scale 1.1 on hover | — |
| Toast "Added to your cart" | Rise 15–18px and fade | .25–.3s |

**Not present in the Canva code** (⚠ 5.7): the "Staggered Rise" entrance on load, fade-and-rise on scroll, card lift, swatch scale, Add to Cart pop, and parallax. These may be Canva page-level animations that don't appear in the exported code.

---

## 5. Decisions needed (assumptions until you say otherwise)

1. **Imagery.** The Canva photos are Canva library images. They aren't supplied files and can't be licensed into a theme. **Assumption:** the theme ships with tasteful placeholders: line drawings of furniture and decor on linen. Every image slot is listed in the README, and the real images are replaced in the theme editor. If you have exported image files, send them and I'll convert them to WebP/AVIF.
2. **One palette.** The near-duplicate inks, creams and borders are unified as in table 1.1.
   - Page background: paper `#f5f1ea` (home and collection). The product page uses cream `#fbfaf7`, which will become a colour scheme rather than a different base.
   - Footer: deep ink `#1e1c19` (home) or `--ink` (product and collection)? **Assumption: `#1e1c19`.**
3. **Body font.** Home and product use **DM Sans**; the collection uses **Work Sans**. **Assumption: DM Sans everywhere**, since 2 of 3 pages use it.
   - Fraunces and DM Sans are both in Shopify's font library. Serving them through the font picker (`font_url`, WOFF2 from Shopify's CDN, `font-display: swap`, headline font preloaded) meets the self-hosted requirement and keeps them merchant-swappable.
   - Shipping WOFF2 files inside `/assets` is possible if you prefer.
4. **Product card and heart.** Two of three pages use a serif title with a square heart.
   - **Assumption:** one shared card with Fraunces title, category eyebrow, price with Save % chip, rating and a square 40px heart (48px tap target on mobile).
   - Quick-add placement is a setting: "below the card" (home and product pages) or "over the image on hover" (collection).
5. **Accessibility tweaks to the visual design.**
   - The 8–9px text (mobile announcement, badges) rises to at least 10px.
   - Olive eyebrows become `#626553` to pass 4.5:1.
   - Muted text on sand bands uses `#5f5952` instead of `#746d65` (which fails at 3.96:1).
   - Tap targets: at least 48px on mobile, per the brief.
6. **Features in the brief but not in the Canva design.** I'll design these in the HAVEN style unless you say otherwise:
   - Mega menu with room images
   - Predictive search results
   - AR "View in your room" (shown only when the product has a 3D model)
   - Free swatch/sample request (adds a configured sample product as its own cart line with a property)
   - Size-guide drawer
   - Dimensions table from metafields, with the line drawing as an optional image
   - "Fits a space up to…" copy
   - Estimated delivery date range (today + min–max business days from settings)
   - White-glove note (shown for products tagged `white-glove` or over a set weight)
   - Bundle checkboxes for "Complete the look"
   - UGC strip, recently viewed, a journal grid section (available but not on the homepage, to keep the Canva order)
   - Cart gift option and upsell
7. **Animations.** **Assumption:** I'll build everything in section 4 exactly as specified, and add the brief's calm extras:
   - Staggered rise for hero text on load
   - Fade and rise on scroll with a grid stagger (IntersectionObserver)
   - Card lift, swatch scale, the Add-to-Cart "Added" pop
   - Optional slow parallax on full-bleed banners only
   - All of it uses transform and opacity, 0.3–0.6s with `cubic-bezier(.2,.8,.2,1)`. It respects `prefers-reduced-motion` and has a global on/off theme setting.
8. **Reviews and ratings.** The Canva figures (4.9 · 128 reviews, star rows, named quotes) are mock data.
   - **Assumption:** ratings and the review summary come only from a reviews app's standard metafields and app block (Judge.me, Okendo, etc.). Nothing shows without real data.
   - Homepage testimonials are merchant-entered blocks with placeholder names.
9. **Breakpoints.** The source uses 620/767/800/900px. **Assumption:** standardise to the brief's mobile (under 750) / tablet (750–989) / desktop (990+).
10. **Base.** **Assumption:** reuse my store-tested Online Store 2.0 backbone, the same one behind Aurelia and Lumière, with a new visual layer and the new home-decor features on top. That backbone covers the cart API and drawer, the variant product form, the Search & Discovery facets, predictive search, recommendations, and the localStorage wishlist. It is already Theme-Check clean.
    - JavaScript is split into a small core plus per-section modules, to stay under the 100 KB gzipped budget.
    - Naming follows Dawn conventions where it doesn't conflict with the existing backbone.

Reply with approval, or with changes to any item in section 5, and I'll start Step 1 (skeleton, tokens, settings, layout, fonts, base CSS).
