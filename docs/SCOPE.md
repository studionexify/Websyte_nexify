# Studio Nexify — Website Scope Discussion (Pre-Design)

## Context
- Repo is empty; greenfield static portfolio + parallax site for www.studionexify.com.
- Goal of this phase: agree on must-do vs. time-waste before choosing visual design.

## MUST DO
- Positioning line: "Design + 3D print, concept to part" — design team is the moat, not printers.
- Industry pages (one per vertical, SEO landing pages): Corporate gifting, Architects/Interiors, Bespoke products, Industrial/replacement parts, Automotive, Religious idols/artifacts, Toys/stationery.
- Portfolio: real photos, before/after (broken part → printed replacement), material + process tag per project.
- Materials & processes page (FDM/SLA/SLS/resin, PLA/PETG/ABS/ASA/Nylon/CF/TPU) — engineers buy on specs.
- Quote/RFQ form with STL/STEP upload + WhatsApp CTA (India buys on WhatsApp).
- Corporate gifting: MOQ, lead time, branding options, catalogue PDF.
- Trust: client logos, process steps, turnaround, "Made in Vadodara, ships pan-India + export".
- Performance: static, <2s LCP on 4G, mobile-first, lazy-loaded images.
- Local + intent SEO: Google Business Profile, schema.org LocalBusiness, per-industry meta.
- Analytics + conversion tracking (GA4/Plausible, form + WhatsApp clicks).

## TIME WASTE (skip / defer)
- Heavy parallax everywhere — use 1–2 hero/section effects only; full parallax hurts mobile + SEO.
- Live 3D model viewer on every product — only for 3–5 hero pieces, if at all.
- Instant online price calculator — custom work varies too much; RFQ wins.
- E-commerce/cart — not a store; defer until a catalogue SKU line exists.
- Blog at launch — only if someone commits to 2 posts/month.
- Multi-language — English first; Hindi/Gujarati only for religious vertical later.
- Chatbot — WhatsApp does the job.
- "And many more" industry list — dilutes; show 6–7 strong verticals.

## Challenges to premises
- Religious idols + toys + automotive on one site risks a confused brand → use segmented industry entry paths from home.
- "Static" conflicts with RFQ file upload → needs Netlify/Formspree/Supabase or similar backend.

## Agreed inputs
- Primary verticals (homepage hero, 3 entry paths): Corporate gifting, Industrial/Automotive, Architects/Interiors.
- Secondary verticals (grid below fold): Bespoke products, Religious artifacts, Toys/stationery, Advanced printing.
- Content: real photos + client list ready → no placeholders, portfolio-led design.

## Existing Shopify site (from search index; direct fetch blocked by sandbox network policy)
- Positioning: custom 3D-printed items for home, office, corporate gifts.
- Collections: fidget toys, keychains, coasters, kitchen, bathroom, vases, desk organisers, storage.
- Sample SKUs: Adhesive Wall Hook ₹99, Hatsune Miku Clicker ₹199, Stackable Glasses Tray ₹439, Wiggle Organiser Small ₹629 / Large ₹1,230, Pumpkin Container ₹659, Remote Holder w/ Tray ₹1,600.
- Materials stated: PLA/PETG/ABS/ASA; print-on-demand; replace-on-proof policy; "made in Vadodara studio".
- Instagram: @studio.nexify ("3D printing & CAD modelling, designed & manufactured in Vadodara").
- Gap: site reads as ₹99–₹1,600 consumer D2C store; zero industrial/architect/automotive proof → new site must reposition to B2B studio.

## Migration must-haves
- 301 redirects for every /products/* and /collections/* URL → matching portfolio/gifting pages (protect existing SEO).
- Convert SKU catalogue → "Gifting Catalogue" + portfolio entries (no prices, "Request quote/bulk").
- DECIDED: Stop D2C. B2B-only static showcase; all CTAs = RFQ form / WhatsApp / bulk quote.
- DECIDED: Fresh brand direction (no legacy colours/fonts carried over).

## Next phase (after agreement)
- Design direction: visual style, palette, typography, parallax moments, page map.
- Stack proposal: static site generator (Astro) + form backend for RFQ uploads + Netlify/Vercel hosting.

## Design decisions (round 2) — SCRAPPED 2026-12-20
- Luxury Atelier direction, plaster/graphite/brass palette, the four parallax moments and the homepage prototype were rejected in full. The earlier version stays in git history (commits 11ebe1d, 63c1f93).
- Still standing (not design): verticals, B2B-only positioning, migration must-haves.
- Stack (default, no preference given): Astro static + Netlify (Forms w/ STL/STEP upload, `_redirects` for Shopify 301s).

## Design decisions (round 3)
- Pending: new visual direction.
- Phase order: lo-fi wireframes → sign-off → UI (visual direction).
- Lo-fi wireframes v1 (2026-12-20): https://claude.ai/artifact/U8wTKhYz3kcv1TRJfcFv2W — Home (desktop + mobile), Industry template, Work index, Project detail, Materials, Corporate gifting, Quote/RFQ. Grayscale, annotated; [BRACKETS] = facts still needed (MOQ, lead times, tolerances, response time, address).
- Reference repos kept (2026-12-20): React Bits (github.com/DavidHDev/react-bits) — motion components for the UI phase, 1–2 islands max for LCP budget; Unsloth (github.com/unslothai/unsloth) — LLM fine-tuning, purpose TBD, not part of the static site.

## PIVOT — v2 (2026-12-20) — supersedes "B2B-only / Stop D2C"
- Site = design-led e-commerce store. Consumers buy only what is shown; options limited to size, colour, variant. No custom consumer requests.
- Sections: Store (Home, Shop/category, Product configurator, Cart), Industrial (inquiry, no cart), Corporate gifting (catalogue + MOQ, bulk via inquiry), Inquiry, About, Contact.
- Wireframes v2 replace v1 on the same canvas (v1 is in the canvas's version history).
- Consequence: "static Astro + Netlify" no longer fits a store with cart/checkout/payments → stack decision reopened (default recommendation: keep Shopify, new theme; preserves existing product URLs, so the 301 migration plan is largely moot).

## DECISION — custom build + v3 boutique direction (2026-12-20)

- **Stack:** custom build (not Shopify). Must build: product/variant catalogue (size · colour · variant), bag, checkout, Razorpay/UPI, GST invoices, stock, order admin, inquiry form with file upload.
- **v2 rejected** as generic template layout. **v3 direction:** "catalogue of objects + studio workshop".
  - Every product has a number (N°014); hero is a build plate, not a banner.
  - Catalogue = typographic Index (museum register), gallery as alternate view.
  - Product page = "build sheet": size / colour / variant as spec rows, live "Your build" ticket.
  - Repeat-visit hooks: live "On the bed now" print log, numbered Drops with countdown, Colour of the month, studio journal.
  - Engineering desk is the one dark page (blueprint grid, case files, datasheet).
  - Gifting = numbered Editions with an inquiry tray; Inquiry = sentence form.
- **Wireframes v3:** https://claude.ai/artifact/U8wTKhYz3kcv1TRJfcFv2W (12 boards: + Drop page/archive, Account).
- **Needs from studio:** real drop cadence, whether printer status can feed the live log, tolerances / build envelope, address, prices per variant.

### Confirmed 2026-12-20
- **Drops:** monthly, numbered. Needs: drop entity (number, name, open time, edition size), pre-launch / live / sold-out states, notify list (email + WhatsApp opt-in), archive of past drops.
- **Live printer status:** confirmed. Needs: printer → server feed (job name, object N°, colour, layer x/y, % done), a "printing / idle / offline" state, and a manual override so a dead printer never shows stale data. Integration depends on printer brand/firmware (open question).
- **Account (added):** OTP sign-in (no passwords); order tracking uses the same printer feed (queued → on the bed % → finishing → shipped); ledger with "Build again"; saved builds; per-drop + per-channel alerts; addresses + GSTIN.

## UI v1 (2026-12-20)
- Wireframes signed off; UI v1 on the canvas's "UI" page: https://claude.ai/artifact/U8wTKhYz3kcv1TRJfcFv2W — 12 boards (Home desktop + mobile, Objects, Product, Bag, Drop, Engineering, Editions, Inquiry, Studio, Visit, Account).
- System: ground #f4f3f0, ink #121212, one accent (ultramarine #2b3cff, swappable on the canvas); product colours only on products (Chalk NX-01, Sage NX-02, Terracotta NX-03, Slate NX-04, Graphite NX-06); Engineering is the one dark page.
- Type: Archivo Expanded 800 (display), Instrument Sans (text), JetBrains Mono (live data only).
- Drawings stand in for photography; launch needs a consistent shoot (object centred on a flat ground).
- Still needed: logo/brand assets, address/phone/email/handle, build envelope, edition MOQs and prices, whether size/colour changes price.
