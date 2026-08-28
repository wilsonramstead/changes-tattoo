# Changes Tattoo and Art Gallery — demo site

Single-page demo built for **Changes Tattoo and Art Gallery**, 2511 Vasco St, Ste 115, Punta Gorda, FL 33950.
Live demo: https://wilsoninnovations.net/changes-tattoo/

- **Wave:** 84 (south file), lead index 7
- **Built:** 2026-08-28
- **Tier:** 2 — dark glow (Night Shift system, ink-wash variant)
- **Palette:** gallery black `#08090A` + ink-wash greys (`#7E888F` / `#B7C0C7` / `#DDE3E8`) as the
  signal color family, plus **one gold-leaf accent `#C2A45C` used as hairlines and small-caps only** —
  never as a filled block. Deliberately clear of Black Label's gold-*foil* label blocks and of Stellar
  Ink's pale-gold-on-indigo starlight; clear of Ministry of Ink (violet/parchment/arch), Belico
  (burnt copper), Aftermath (violet), Blckline (crimson), Dixie Station (railroad), Unk's (tobacco),
  Lucky Dawg (emerald), Mark Davern (sepia/wax), Big Daddy's (carnival), Artisan's Hideaway
  (pine/brass) and the Emberline template (sienna/sol-gold).
- **Fonts:** Seaweed Script (fluid-ink display — wordmark, hero mark, artist names, closing line;
  short strings only, tuned up in size for legibility and never used for body copy or numerals) +
  Inter (all body copy, labels, buttons, hours, numerals).
- **Motif:** the gallery frame + the ink wash. Double-hairline frames on every card (outer neutral
  hairline, inner gold-leaf hairline), museum-plate section labels, and organic SVG ink-wash blooms
  (`feTurbulence` + `feDisplacementMap`) behind the page.

## Zero tattoo imagery — honored

Hard mandate for this build: **no tattoo photos, no tattooed skin, no flash art, no machines or
needles, no stock or AI tattoo art.** Screen results:

- **Own GBP photos:** none shipped. For a tattoo studio the own-photo set is tattoo-content dominated;
  nothing cleared an "abstract / interior-only, zero tattoo content" bar, so the build went fully
  typographic and abstract. The business's own **"Art Gallery"** identity is what carries the visual
  design instead: CSS/SVG ink washes and brush-edge textures (Belico / Black Label / Mark Davern /
  Ministry of Ink precedent).
- **Stock:** none. No Unsplash download was made, so no photo IDs are consumed and no cross-wave
  collision is possible. Pre-commit ID grep across `websites/*/index.html`, `websites/*/README.md`
  and `templates/*/index.html` returns nothing for this build.
- **GPS-watermark rule / foreign-brand rule:** not applicable — no photographs shipped, so no location
  overlays, timestamps, third-party logos, stock-house marks or vehicle wraps can ride along.
- **og:image:** `images/og-preview.jpg` — a PIL-rendered abstract card (ink-wash blooms, film grain,
  double gold-leaf frame, Seaweed Script wordmark, rating, phone). 1200×630, 69 KB, zero photography.

## Facts used (all from the Google Business Profile / verified manifest data)

- Phone **(941) 844-3149** — used in every display string, `tel:`/`sms:` link, JSON-LD and og card.
- Rating **5.0 across 53 Google reviews** — full display (rating ≥ 4.4). The aggregate appears as a
  score block and a stars line; it is never styled as a quote.
- Hours: Mon 10:00 AM–7:00 PM · **Tue closed** · Wed 11:00 AM–7:00 PM · Thu 10:00 AM–7:00 PM ·
  Fri 10:00 AM–7:00 PM · Sat 10:00 AM–8:00 PM · Sun 10:00 AM–8:00 PM.
- Address: 2511 Vasco St, Ste 115, Punta Gorda, FL 33950 (commercial suite — map link included).
- Artists named exactly as the reviews evidence them: **Aly** and **Jeff**. No owner is named
  anywhere, because the owner is unconfirmed.
- Services listed are only those a review evidences: fine line, lettering, memorial pieces, cover-ups,
  custom work from a customer's idea, and long detail sessions.
- Reviews quoted **verbatim**, first name + last initial, **no dates**, 2-column desktop grid /
  1-column mobile.

## Memorial / handwriting work — how it is handled

One reviewer describes a memorial piece for her grandmother and a tattoo made using her father's
handwriting. That story appears **only inside her verbatim review card**. The page's own copy never
retells it, never quotes a fragment of it as a headline or pull-quote, and never builds a section
around it. Elsewhere the site lists "Memorial pieces" and "Lettering" plainly, as craft categories
alongside the other services — no dramatization, no emotional selling.

## Not claimed (left out for lack of evidence)

- No owner name, no founding year, no license or certification numbers, no pricing, no email address,
  no booking or deposit system, no aftercare policy, no walk-in promise, no piercing or other services
  beyond what a review evidences, no geo coordinates in the JSON-LD.
- The site does **not** assert that "Aly" and "Alex" (both appear in reviews) are the same person.
  That is a question for the call, not an assumption on the page.
- The gallery half of the business name is honored through abstract art direction only — the page
  makes no claim about what art hangs in the shop or whose it is.

## Build rules honored

- `noindex` meta + removal comment in `<head>`.
- Exactly one footer credit → https://wilsoninnovations.net.
- og:image and og:url absolute; JSON-LD `["TattooParlor","ArtGallery"]` with address, phone,
  aggregateRating and openingHoursSpecification.
- **No contact forms** — phone and SMS CTAs only.
- **No fixed bottom mobile call bar.**
- Mobile header: brand wraps to two lines, no clipping; call CTA flush right at all widths;
  icon-only below 640px, full number above.
- H1 is 2 lines at 390px (script wordmark + letterspaced subtitle); document width equals viewport
  width at 390px — no horizontal scroll.
- Interactive targets ≥ 44px (the visually-hidden skip link excepted).
- Scroll reveals are JS-gated via an `html.js` class — with JavaScript disabled every element renders
  at full opacity (verified: 0 of 32 reveal elements hidden with JS off).
- Base image rule includes **`height:auto`** (`img,svg{max-width:100%;height:auto;display:block}`).
- `prefers-reduced-motion` disables blooms, reveals and hover transitions.

## Call items for Wilson

1. **Confirm the owner.** Google lists no owner; the reviews only name artists. Ask who owns the shop
   so a name can be added (the demo deliberately names none).
2. **Aly / Alex.** Reviews use both names. Confirm whether that is one artist under two names or two
   people, then fix the artist section accordingly.
3. **Hours check.** Wednesday opens at 11:00 AM while every other open day starts at 10:00 AM, and
   Tuesday is the closed day. Worth confirming the current week.
4. **Painted-phone check.** Confirm the number on the door/sign at 2511 Vasco St matches
   (941) 844-3149 — a mismatch is the usual pitch opener.
5. **Website status.** Verified as *no website* at enrichment; re-check at the call in case one has
   appeared since.
6. **Photos.** The demo ships zero photography by design. If they want their own studio or artwork
   photos in it, that is a same-day change and a good reason for a second touch.
7. **Referral angle.** One reviewer says Jeff came recommended by another tattoo artist — artist-to-artist
   referral is the strongest credibility line the shop has, and it is already on the page.
