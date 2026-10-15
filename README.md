# Haven: Shopify OS 2.0 theme for HAVEN & CO. (home decor)

Built from the Canva designs:
- [homepage](https://wonderland-toys.my.canva.site/haven-co-shopify-home-decor-homepage/)
- [product page](https://wonderland-toys.my.canva.site/haven-co-shopify-home-decor-homepage/page-2)
- [collection page](https://wonderland-toys.my.canva.site/haven-co-shopify-home-decor-homepage/page-3)

The look is warm paper and ink, Fraunces uppercase headlines with DM Sans text, square forms, hairline rules, and editorial full-bleed photography.
The approved design audit (tokens, section inventory, components, animations, decisions) is in [`_design-source/AUDIT.md`](_design-source/AUDIT.md).

---

## 1. Install
1. **Zip upload:** go to *Online Store › Themes › Add theme › Upload zip file* and choose `haven-home-decor-theme.zip`. Alternatively, push with the CLI:
   ```bash
   shopify theme push --store <store>.myshopify.com --unpublished
   ```
2. **Customize:** every section, block, colour, font and spacing value is editable in the theme editor.
3. **Develop:** run `shopify theme dev --store <store>.myshopify.com` for local development, and `shopify theme check` to lint (currently 0 offenses).
   Push changed files with `--only` so theme-editor edits aren't overwritten. If a section gains new settings, push it before the templates that use them.

**Fonts:** Fraunces (headings) and DM Sans (body). Both are served by Shopify's font library as WOFF2 with `font-display: swap`, and both are preloaded. Change them in *Theme settings › Typography*.
**Dependencies:** none. There are no jQuery or framework dependencies.

## 2. Theme settings
| Group | What it controls |
|---|---|
| Logo & favicon | Logo, logo on dark backgrounds, width, wordmark style |
| Colors | 8 colour schemes, primary action colour (button hover, checkout, filled heart), light button for photos, image-stage colour, stars, badges, New badge, low-stock text |
| Typography | Heading and body font pickers, heading and body scale, uppercase headings, eyebrow style |
| Layout | Page width (1420px), section spacing (108px), card/media/button radius (0 = square), button weight |
| Animations | Global on/off, fade-and-rise on scroll, parallax on banners, card lift, shadow strength |
| Product cards | Style (plain / boxed / bordered), image ratio, quick-add position (below / over image), hover lifestyle image, colour swatches, category, rating, badges, Save %, New days, low-stock threshold |
| Cart | Drawer or page, free-shipping threshold ($150), recommendations, promo code, order note, gift option and label |
| Wishlist | On/off and wishlist page (browser storage, no app) |
| Delivery | Minimum and maximum business days for the delivery estimate, white-glove tag |
| Search | Predictive search, popular-search chips |
| Social media | Instagram, TikTok, Pinterest, Facebook, YouTube, X |

### Colour schemes
| # | Name | Hex | Used for |
|---|---|---|---|
| 1 | Paper | `#f5f1ea` | Page background |
| 2 | Cream | `#fbf9f4` | Trust strip, details, FAQ, menus |
| 3 | Linen | `#eee9e1` | Testimonials, highlights, reviews, "You may also like" |
| 4 | Sand | `#e9e2d7` | Split panels, editorial tiles, dimensions, "Complete the room" |
| 5 | Ink | `#292622` | Announcement bar, newsletter |
| 6 | Deep | `#1e1c19` | Footer |
| 7 | Espresso | `#3b332d` | "Made to be felt" craftsmanship panel |
| 8 | Olive | `#6f725c` | Collection newsletter band |

## 3. Pages and sections (Canva order)
**Home:**
1. Announcement bar
2. Header: sticky, mega menu with collection images, predictive search, wishlist and cart counts
3. Hero
4. Trust strip
5. Shop by room
6. Best sellers
7. The art of slow living
8. New arrivals
9. The natural collection
10. Find your style
11. Shop the look (hotspots with add to cart)
12. Small details, big difference
13. Made for real homes
14. Home, your way (social mosaic)
15. Newsletter
16. Footer: menus, social links, country/language selectors, payment icons

**Product:**
- **Gallery:** lifestyle image first, thumbnails underneath, zoom, video, 3D, and "View in your room" AR.
- **Buy box** (sticky on desktop): category, title, rating, price with Save %, description, swatches and option pills, size-guide drawer, dimensions summary, quantity with Add to cart, Buy it now, free sample request, delivery estimate with white-glove note, returns, payment icons.
- **Sections below the buy box:**
  1. Why you'll love it
  2. Details, made simple (accordions)
  3. Details & dimensions
  4. Made to be felt
  5. Designed for real life
  6. Complete the look (bundle with checkboxes)
  7. Reviews
  8. Questions, answered
  9. You may also like
  10. Styled by you (UGC)
  11. Recently viewed
  12. Final banner
- **Mobile:** a sticky add-to-cart bar.

**Collection:**
- **Banner:** photo with a frosted card.
- **Category links.**
- **Toolbar:** product count, Filter drawer, sort, and a 2 / 3 / 4 column toggle.
- **Editorial tiles:** "The pieces that anchor a room" above the first row, and "Designed to live with" after it.
- **Product grid:** 2 columns on mobile and 4 on desktop, with quick add over the image, active-filter chips, Load more with "Showing x of y", and an empty state.
- **After the grid:** Complete the room, a considered way to furnish, and the olive newsletter band.

**Also styled:** cart drawer and cart page (free-shipping bar, order note, gift option, upsell), search results, blog, article (style guides), 404, password and account pages.

**Optional sections** (add from the theme editor, on any page):
- Slideshow
- Collection grid and Collection spotlight
- Editorial cards
- Image with text
- Statement strip
- Icon columns
- Material guide (fabrics)
- Shop by budget
- Made to order (bespoke process)
- Promise band
- Showrooms
- Size guide
- Material tabs
- Comparison table
- Steps
- FAQ
- Timeline
- Founder's note
- Editorial collage
- Design appointment
- Style finder quiz
- Complete the room (bundle)
- Countdown
- Logos
- Scrolling text
- Video
- Shoppable gallery
- Blog posts
- Rich text
- Custom Liquid

### Additional sections
- **Video reviews (TikTok style).** 9:16 cards that play muted while in view or on hover, with progress bars, a mute toggle and a tagged-product chip. Tapping a card opens a full-screen vertical feed: swipe or scroll, arrow keys, and mute / shop / share buttons. Upload vertical MP4s to each block (or paste a direct MP4 link). Videos never autoplay for visitors who have reduce-motion turned on.
- **Image with text.** Layouts: split, panel, inset, and the new floating card.
- **Multirow.** Split or overlapping-card rows, a 50/50 or 60/40 image width, an alternating side, and an optional colour band per row.
- **Multicolumn.** Image, icon, numbered or text styles; 2–5 columns; left or centred; swipeable on mobile.
- **Room makeover.** Drag-to-compare before/after slider (keyboard accessible) with up to 4 shop-the-room products.
- **Room gallery.** Swipeable room cards with a label, copy and product thumbnails.
- **Collection mosaic.** One large tile plus four small ones; the large tile can sit left or right.
- **Fabric swatches.** Colour dots or fabric photos with names and notes, plus a CTA to order free samples.
- **Will it fit?** Shoppers enter their space and doorway; the section compares them with `custom.width` / `custom.depth` / `custom.height`. Add it to the product template. It hides when the product has no dimensions.
- **By the numbers.** Large figures that count up once when scrolled into view. The demo figures (30-day returns, 1-year warranty, 5 samples, 40+ fabrics) must be replaced with your real policies.

## 4. Metafields to create
*Settings › Custom data › Products › Add definition.* Fields without values are hidden automatically. No invented values are ever shown.

| Name | Namespace & key | Type | Used by |
|---|---|---|---|
| Width / Depth / Height | `custom.width`, `custom.depth`, `custom.height` | Dimension (or single line text) | Dimensions summary in the buy box, Details & dimensions table |
| Seat height | `custom.seat_height` | Dimension | Dimensions table |
| Weight | `custom.weight` | Weight | Dimensions table |
| Overall dimensions | `custom.dimensions` | Single line text | Dimensions table, Dimensions accordion |
| Materials | `custom.material` | Single line text | Materials line, dimensions table |
| Finish | `custom.finish` | Single line text | Materials line, dimensions table |
| Care instructions | `custom.care` | Multi-line text | Materials & care accordion |
| Fits a space | `custom.fits_space` | Single line text | "Fits a space up to…" helper |
| Dimension drawing | `custom.dimension_image` | File (image) | Details & dimensions drawing |
| Product story | `custom.product_story` | Multi-line text | "Made to be felt" panel |
| Shipping note | `custom.shipping_note` | Single line text | Shipping & delivery accordion |
| Lead time | `custom.lead_time_min`, `custom.lead_time_max` | Integer (business days) | Estimated delivery date |
| White-glove | `custom.white_glove` | True/false (or tag `white-glove`) | White-glove delivery note |
| Complete the look | `custom.complete_the_look` | List of products | "Complete the look" bundle |
| Category label | `custom.collection_label` | Single line text | Label above the product title |
| Badge | `custom.badge` | Single line text | Card badge (a `badge:Text` tag also works; tag `new` for the New badge) |

**Room and style** work best as Search & Discovery filters. You can use product tags (`living-room`, `bedroom`, …) or metaobject-backed metafields (`custom.room`, `custom.style`). The Style finder quiz uses `filter.p.tag=…` parameters you can edit.

## 5. Apps
- **Shopify Search & Discovery** (free):
  - collection filters for price, material, colour, room, style and availability
  - complementary products for "Complete the look" and "You may also like"
- **Reviews:** Judge.me, Okendo or Shopify Product Reviews.
  - Stars and scores come from the standard `reviews.rating` metafields.
  - Add the app block inside the **Reviews** section, and set the "Write a review" link.
  - Without an app, ratings stay hidden.
- **Wishlist:** built in (localStorage), with hearts on cards and product pages, a header counter and a wishlist page.
  - To swap it for an app, turn it off in *Theme settings › Wishlist*.
- **Fabric samples:** create a $0 "Fabric sample" product and pick it in the product page's **Free sample request** block.
  - It is added as its own cart line, with the product and finish as line properties.
  - Sample apps can replace the block.
- **AR / 3D:** upload a GLB/USDZ model to the product media. The 3D viewer and "View in your room" button appear automatically.

## 6. Placeholder images to replace
Until you add photos, each image slot shows a warm line drawing.

| Where | Image | Size tip |
|---|---|---|
| Hero | Wide lifestyle photo, optional mobile crop | 2800px wide, subject on the right |
| Shop by room / Find your style | 4 portrait photos each (or collection images) | 900 × 1300px |
| The art of slow living, Made to be felt | Lifestyle photos | 1600 × 1200px |
| The natural collection, Small details, Designed for real life, Final banner | Wide photos | 2800px wide |
| Shop the look | Room scene, then set hotspot positions per product | 1800 × 1600px |
| Home, your way / Styled by you | 5–6 square photos | 800 × 800px |
| Collection banner | Collection image | 2400 × 900px |
| Editorial tiles in the collection grid | 2 landscape photos | 1400 × 1000px |
| Dimensions | Line drawing (or `custom.dimension_image`) | 1200px square |

## 7. Animations
- **Load:** a staggered rise on the hero text.
- **Scroll:** fade and rise, staggered across grids.
- **Hover:** image zoom, card lift, and a swatch scale on tap.
- **Interaction:**
  - accordion height ease, and "+" turning into "×"
  - cart drawer slide-in
  - "Added ✓" pop on add to cart
  - gentle parallax on banners
- **Technique:** transform and opacity only, 0.3–0.7s, `cubic-bezier(.2,.8,.2,1)`.
- **Turning motion off:** content is never hidden waiting for an animation. With *Animations › Enable animations* off, or when the visitor's device asks for reduced motion, everything appears immediately with no motion.

## 8. QA checklist (verified on a development store)
- [x] Online Store 2.0: JSON templates, header/footer section groups, schemas with settings, blocks and presets, app blocks (product info, reviews)
- [x] Theme Check: 144 files, 0 offenses. Shopify push validation: no errors
- [x] Home: all Canva sections in order. Hotspot popover with add to cart, wishlist count, quick add "Added ✓", cart drawer
- [x] Cart: drawer and page, free-shipping bar, quantity, remove, gift option saved as cart attributes, order note, promo code, checkout
- [x] Product:
  - lifestyle-first gallery with thumbnails, zoom, video, 3D/AR (when a model exists)
  - option pills and swatches
  - delivery date estimate with business days
  - dimensions summary and table hidden without metafields
  - sample request, sticky mobile bar, accordions
- [x] Collection: frosted-card banner, category links, Filter drawer (Search & Discovery), sort, 2/3/4 toggle, editorial tiles in the grid, active chips, Load more
- [x] Search: predictive results and the search page with popular chips
- [x] Responsive at 1534 / 390 / 375 / 320: no horizontal overflow, tap targets at least 24px (cards 48px on mobile), text at least 9.5px
- [x] Reduced motion and animations-off: all content visible
- [x] Accessibility: skip link, landmarks, one H1 per page, labelled controls, keyboard dialogs and accordions, visible focus (olive ring), WCAG AA contrast (adjusted colours in AUDIT.md)
- [x] SEO: titles, meta, canonical, Open Graph; JSON-LD for Product, BreadcrumbList, Organization, WebSite and Article
- [x] Performance: deferred vanilla JS with no libraries (theme.js plus a product-only `product-extras.js`), per-section CSS, responsive `image_url` srcsets, lazy loading, `fetchpriority="high"` on the hero image only

## 9. Assumptions (for review)
1. **Imagery:** Canva library photos can't be licensed into a theme, so line-art placeholders ship instead (list above).
2. **One palette:** the three pages' near-identical inks and creams are unified (AUDIT §1.1). The footer uses deep ink `#1e1c19`.
3. **Body font:** DM Sans everywhere. The collection page used Work Sans.
4. **Shared product card:** serif title, category, price with Save %, rating, swatches, and a square heart (48px tap area on mobile). Quick add sits below the card on home and product pages, and over the image on the collection page.
5. **Accessibility over the design:**
   - 8–9px labels raised to at least 10px.
   - Olive text darkened to `#626553`, and muted text on sand panels darkened to `#5f5952`, for AA contrast.
   - Heading letter-spacing is a little looser than in Canva (−0.015em instead of −0.05em), so uppercase words don't run together on the web font.
6. **Features not drawn in Canva** were designed in the Haven style:
   - mega menu images
   - AR button
   - sample request
   - size-guide drawer
   - delivery estimate and white-glove note
   - bundle checkboxes
   - UGC strip
   - gift option
   - showroom and material sections
7. **Reviews, ratings and testimonials:**
   - The Canva figures (4.9 · 128 reviews, named quotes) are mock data and are not reproduced.
   - Ratings come only from a reviews app.
   - Testimonial names are placeholders ("Customer name") until you enter real quotes.
8. **Collection category links** are menu-like blocks you point at your collections.
9. **Dimensions:** the "Details & dimensions" table and the "Complete the look" bundle hide on live pages until products have real data, so no invented measurements or products show.
10. **Breakpoints:** standardised to mobile under 750px, tablet 750–989px and desktop 990px and up.
11. **Order note and gift message:** saved as cart attributes ("Gift", "Gift message") and the cart note.
12. **Release zip:** the QA pages `templates/index.sections-demo*.json` (`?view=sections-demo`, `-2`, `-3`) are excluded from the zip.

## Keeping in step with the store builder

The store builder's copy (`store-builder/themes/haven/src`) is the live version. It has these, applied there:
- the hardening passes
- the theme editor in nine languages (`t:` keys, `locales/*.schema.json`)
- the add-ons kits in `scripts/theme-addons`, including the product-information blocks: Emoji benefits, Urgency text, Clickable discount, Shipping checkpoints and Quantity selector

This repo was synced from that copy on 2026-10-15.

After changing files here:
1. Commit, then import the theme: `node scripts/import-theme.mjs haven ../haven-home-decor-theme`
2. Key and translate any new editor labels:
   - `node scripts/theme-schema-i18n.mjs haven`
   - `railway run node scripts/i18n-translate.mjs schema`
3. Copy `themes/haven/src` back here, so the two stay identical.

Never import an older checkout of this repo: it would undo the fixes made in the app.
