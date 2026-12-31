# Progress

## Done
- Phase 1: schema, UK seed data for 3 pets, TypeScript types.
- Phase 2: pure calculation engine + simulator page.
- Phase 3: nearby vets via Overpass (`/api/vets`).
- Phase 4: lifetime TCO and stress tests (insurance, emergency year, assumptions).
- Phase 5: side-by-side table, landlord resume and shopping checklist (print / copy).
- Accounts: Supabase sign-in, saved scenarios, security hardening (RLS, grants, encryption, rate limits, CSP, CI scans).
- Omega orchestration setup (CLAUDE.md, docs, agents, reflect skill, compaction at 40%).
- Redesign: Satoshi everywhere, Fluent Emoji + Phosphor art (MIT), editorial hero, illustrated species tiles, bento results, warm paper/vermillion palette (light + dark).
- Exact-location Google map (follows system theme); anti-AI-look pass (game-icons silhouettes, plain copy, flat layout); shopping checklist with product links, quantities, kit toggles and live total.

- Supabase connected (free plan, project ayginbjemclefyrirbmt): migrations + seed applied, security.sql passes live, sign-in rate limit verified end to end.
- Product reader works without Supabase (memory rate limit); shopping list pictures downscaled in the browser.
- Accessibility pass (axe 0 violations, 44px targets, AAA body text); offline UK data (outcodes, districts, shelters, pet shops, labels); zoomable labelled map with search, markers and geolocation.

- Coordinate readout and entry removed; single dark navy + coral design with white text; no dark text on screen (filled controls use deep fills).
- Design pass: hero tiles replaced by the three pets standing on the header rule; pet cards in one aligned row on wide screens; chart, table, vets, nearby and breakdown are ruled sections instead of boxed cards; quieter Side by side table.

## Next
- Deploy (e.g. Vercel) and set the Supabase site/redirect URLs and env vars there; add a Google Maps key for street-level maps.
- Test a real sign-up confirmation email end to end.
- Parks near the postcode for dogs; more species in seed.json.

## Log
- 2026-11-27: Phases 1–5 built and pushed.
- 2026-11-28: Supabase accounts + security hardening. Omega setup added.
- 2026-11-28: Redesign via orchestrated workers (2 Haiku builders, Sonnet engineer, Sonnet reviewer); every check rerun by the orchestrator.
- 2026-11-28: Map, anti-AI pass, product link reader (SSRF-safe) and shopping list; tested against the user's real Max & Woody's and Moonbox pages.
- 2026-11-28: Zoomable map with county/city/town labels, offline place search, fly-to, markers for nearby shelters and shops; geolocation allowed for self; Supabase connected (free plan).
- 2026-11-29: Navy + coral single dark design with white text (user picked from three options).
- 2026-11-29: White text on every filled control and marker; reflect run.
- 2026-11-30: Removed the unused `--accent-hover` token and its known-issues note.
- 2026-12-01: README map ID note now says the map uses the dark colour scheme, not the system theme.
- 2026-12-02: README structure note no longer calls the layout a target for upcoming phases; every listed file exists.
- 2026-12-03: README setup step now says `supabase db push` applies all three migrations, not both.
- 2026-12-04: README structure now lists all three migrations, not only init.sql.
- 2026-12-05: README `npm test` comment now says it runs every lib/*.test.ts, not only engine, validation and crypto.
- 2026-12-06: README Commands now lists `npm run typecheck`, `npm run art` and `npm run data`.
- 2026-12-07: README structure now lists `lib/shopping.ts`.
- 2026-12-08: README structure now lists `lib/product.test.ts` and `lib/shopping.test.ts`.
- 2026-12-09: README structure now lists `components/RegionMap.tsx` and `components/PointMap.tsx`.
- 2026-12-10: README structure now lists the MapLabels, PlaceSearch, NearbyPlaces and Icon components.
- 2026-12-11: README structure now lists `scripts/gen-art.mjs`.
- 2026-12-11: Design pass on the simulator (layout and hierarchy only; palette and tokens unchanged).
- 2026-12-12: README structure now lists `scripts/gen-uk-map.mjs`.
- 2026-12-13: README structure now lists `scripts/gen-places.mjs`.
- 2026-12-14: README structure now lists `scripts/gen-outcodes.mjs`.
- 2026-12-15: README structure now lists `scripts/gen-uk-districts.mjs`.
- 2026-12-16: README structure now lists `scripts/gen-labels.mjs`.
- 2026-12-17: README structure now lists `scripts/data-util.mjs`.
- 2026-12-18: README structure now lists `lib/map-view.ts` and its test.
- 2026-12-19: README structure now lists `lib/search.ts` and its test.
- 2026-12-20: README structure now lists `app/globals.css`.
- 2026-12-21: README structure now lists `lib/labels.ts` and its test.
- 2026-12-22: README structure intro no longer says `labels.ts` is unlisted; it names the generated lib files that are.
- 2026-12-23: Known issues no longer says postcode lookup fails in the artifact preview (it uses the bundled outcode data); only Print does.
- 2026-12-24: README structure no longer says `lib/data.ts` reads seed.json only until Supabase is linked; it is linked and the app still reads the file.
- 2026-12-25: README security headers row no longer lists Permissions-Policy twice.
- 2026-12-26: README structure now says the simulator takes 1 to 3 pets, not 2 or 3.
- 2026-12-27: README Credits now give the ONS licence and the "Contains National Statistics" notice as separate sentences; two had been run together.
- 2026-12-28: README Commands now lists `npm run build` and `npm start`.
- 2026-12-29: README Database notes no longer say boarding only feeds the what-if toggles; nights away put it in the monthly cost.
- 2026-12-30: README SSRF row now says product lookups are limited in memory when Supabase is not set up.
- 2026-12-31: README map privacy note now says the exact point also goes to Postcodes.io, not only to `/api/vets`.
