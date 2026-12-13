# Data refresh log

Newest first. Each daily refresh adds an entry (see `tools/REFRESH.md`).

## 2026-12-14
- Exchange rates: €1 ≈ A$1.66 (ECB 1.6561 on 11 Dec; was 1.64). ECB 11 Dec: GBP 0.835, CHF 0.930, CZK 24.50,
  HUF 368.4, PLN 4.47, SEK 11.28, NOK 10.73, TRY 55.4. Others unchanged.
- Entry rules: ETIAS — still no official date. One secondary site (schengentraveler.com) says the Commission stated on
  1 Dec 2026 that ETIAS is "planned to start in the second quarter of 2027"; not found on travel-europe.europa.eu, so
  the app's "widely expected in 2027" wording is unchanged — check the official page next week. UK ETA £20, Türkiye
  visa-free, Russia "Do not travel" — no changes found.
- Cities reviewed: **Barcelona** — T-casual ~€12.15 → €13 (TMB 2026 fares from 15 Jan, barcelonasecreta.com);
  Aerobús ~€7.25 → €7.45 (aerobusbarcelona.es); Montserrat ~€40 → ~€50 Trans Montserrat (Sept 2026 article);
  Sagrada Família ~€26 / towers ~€36 and Park Güell €18 confirmed. Barcelona's tourist tax roughly doubled from
  1 Apr 2026 (e.g. €3.40 + up to €8 city surcharge per night at 4★, idealista) — the app's generic "€1–10" hotel-tax
  hint may undershoot for Barcelona. **Madrid** — 10-trip Metrobús ~€12.20 → €7.30 (esmadrid.com, valid to
  31 Dec 2026); single €1.50–2 and €33 airport taxi confirmed.
- Unverified / left as is: Casa Batlló (dynamic €29–55); Mezquita de Córdoba (€13–15 vs official snippet); Prado and
  Royal Palace prices not found; Barcelona/Madrid hotels and halal places not re-checked.
- Note: the smoke test's headless browser can't reach cdn.jsdelivr.net (blocked by the session network); all tests still PASS.
- Rotation stopped after: bcn, mad. Next: svq, grx.

## 2026-12-07
- Exchange rates: €1 ≈ A$1.64 (ECB 1.6444 on 4 Dec; was 1.65). ECB 4 Dec: GBP 0.834, CHF 0.922, CZK 24.40, HUF 369.7,
  PLN 4.45, SEK 11.24, NOK 10.75, TRY 55.1. DKK, ISK, RON, RSD, MKD, ALL, RUB unchanged.
- Entry rules: ETIAS — still no start date (early-December reporting; Commission will give several months' notice);
  UK ETA £20 (no further change reported); Türkiye visa-free 90/180 for Australians since 17 Apr 2026; Russia
  "Do not travel" (Smartraveller, DFAT). No changes.
- Cities reviewed: **Milan** — Malpensa Express €13 → ~€15 one way (MilanoFree, Hemenhesap 2026; official tariff PDF
  not readable); metro €2.20 per 90 min and €7.60 day ticket confirmed (atm.it); paper tickets reportedly withdrawn from
  1 Jan 2026 (contactless only — app text already says "tap contactless"); Last Supper €15 + fee, closed Mondays,
  confirmed. **Amalfi Coast (Sorrento)** — Blue Grotto ~€18 → €19 entry + ~€24 boat (capri.net); Pompeii ~€22 → €20
  (€25 Pompeii+) from 12 Jan 2026 (pompeiisites.org, as for Rome).
- Unverified / left as is: Sforza Castle museums (€5 vs €10 across 2026 guides); Duomo rooftop lift (€20–28); Curreri
  airport bus fare; Milan/Sorrento hotels and halal places not re-checked.
- Rotation stopped after: mil, amf (end of cities-italy.js). Next: bcn, mad (cities-iberia.js).

## 2026-11-30
- Exchange rates: €1 ≈ A$1.65 unchanged (27 Nov ECB AUD rate not found; 20 Nov 1.6487). ECB 27 Nov: GBP 0.837 → 0.835,
  CHF 0.922 → 0.916, SEK 11.21 unchanged (Central Bank of Malta, Bank of Finland). Others unchanged.
- Entry rules: ETIAS — still no date (EU site "not in operation" as of 18 Nov, europeentryguide.com); UK ETA £20,
  Türkiye visa-free, Russia "Do not travel" — no news, no changes. Venice 2027 access-fee dates still not official
  (cda.ve.it: published once the 2027 acts are approved; press: 72 days, 26 Mar – 15 Aug, €10 cap) — no change.
- Cities reviewed: **Florence** — Uffizi "~€25–29 (peak season)" → €25 (~€29 online), €16 from 16:00 (winter
  discount discontinued; uffizi.it, 2026 guides); Accademia ~€16–20 → €20 online (€16 + €4 fee) from 1 Feb 2026;
  Palazzo Vecchio ~€15 → ~€18 (Feb 2026 price, 2026 guide); airport tram €1.70 → ~€2 (single fare rose 1 Aug 2026 per
  2026 guides); Brunelleschi Pass €30 and Pisa tower ~€20 confirmed. **Venice** — no price changes made.
- Unverified / left as is: Venice vaporetto single (app €9.50; one guide says ~€7 — not credible enough to change),
  24 h pass, Doge's Palace (resellers ~€35 vs app ~€30) and St Mark's prices — check official ACTV / MUVE sites next
  time; Florence/Venice hotels and halal places not re-checked.
- Rotation stopped after: flr, vce. Next: mil, amf.

## 2026-11-23
- Exchange rates: €1 ≈ A$1.65 (ECB 1.6487 on 20 Nov; Bloomberg 1.6470; was 1.63). ECB 20 Nov: GBP 0.837, CHF 0.922,
  CZK 24.47, DKK 7.475, HUF 373.6, PLN 4.46, SEK 11.21, NOK 10.72, ISK 137.2, TRY 55.6. RON (13 Nov) and RSD/MKD/ALL/RUB
  unchanged.
- Entry rules: ETIAS — still no start date announced (latest reporting: none as of the eu-LISA autumn meetings; 2027
  expected); UK ETA £20, Türkiye visa-free, Russia "Do not travel" (13 Jul 2026) — no changes.
- Cities reviewed: **Budapest** — Parliament ~€30 → 14,000 Ft (~€37) for non-EEA visitors from 1 Jan 2026
  (parlament.hu); 100E airport bus 2,200 → 2,500 Ft (bkk.hu); Rudas ~€25 → 12,000 Ft Mon–Thu / 15,000 Ft Fri–Sun, no
  under-14s (2026 price guides); Széchenyi ~€30–35 consistent. **Rome** (first city of cities-italy.js, which follows
  cities-central.js in the page's load order) — Borghese ~€15–22 → €18 incl. €2 booking fee
  (galleriaborghese.cultura.gov.it); Pompeii ~€22 → €20 / €25 Pompeii+ from 12 Jan 2026 (pompeiisites.org); Vatican
  Museums €25 online, metro €1.50, Leonardo Express €14, Fiumicino taxi €55 confirmed.
- Unverified / left as is: Colosseum (€18 + €2 vs "from €25" in 2026 guides — check coopculture.it); St Peter's dome
  (€6–12); BKK 24/72-hour pass prices; Budapest/Rome hotels and halal places not re-checked.
- Rotation stopped after: bud, rom. Next: flr, vce.

## 2026-11-16 (first weekly run)
- Schedule: the refresh now runs weekly (Mondays 9:58 Sydney time) instead of daily; still ~2 cities per run.
- Exchange rates: €1 ≈ A$1.63 (ECB 1.6288 on 13 Nov; was 1.62). ECB 13 Nov: CZK 24.42, DKK 7.476, HUF 365.6, PLN 4.41,
  SEK 11.11, NOK 10.57, RON 5.35, TRY 55.7. GBP/CHF (12 Nov), ISK (10 Nov), RSD/MKD/ALL/RUB unchanged.
- Entry rules: ETIAS — EU portal still "not in operation", no date; next eu-LISA board meeting 17–19 Nov 2026 (Newland
  Chase) — watch for an announcement. UK ETA £20, Türkiye visa-free, Russia "Do not travel" — no changes. Smartraveller
  levels: Serbia, Montenegro, North Macedonia "normal precautions"; Bosnia & Herzegovina, Albania, Türkiye "high degree of
  caution".
- Cities reviewed: **Salzburg** — Hohensalzburg €19.20 all-inclusive confirmed (festung-hohensalzburg.at); Hellbrunn
  ~€15 → ~€16.50, open 28 Mar – 1 Nov 2026 (Ticketlens, hellbrunn.at). **Prague** — PID fares 2026: 30 min 36/39 Kč,
  24 h 140/150 Kč app/paper (pid.cz; was ~30/~120 Kč); Jewish Museum ~500 → ~600 Kč (jewishmuseum.cz); Old Town Hall tower
  ~300 → ~350 Kč (guides; prague.eu reduced 230 Kč); Prague Castle 450 Kč confirmed.
- Unverified / left as is: Mozart's Birthplace (€14–18 across sources); Airport Express bus now reportedly 200 Kč (not in
  the app text); Hallstatt bus route; Salzburg/Prague hotels and halal places not re-checked.
- Rotation stopped after: szg, prg. Next: bud and the next city file.

## 2026-11-14 (Saturday — no new ECB rates)
- Exchange rates: unchanged (€1 ≈ A$1.62; latest dated close found 1.6212 on 9 Nov, live quotes ~1.624).
- Entry rules: ETIAS — still no date (Gulf News: 2026 timeline scrapped); UK ETA, Türkiye, Russia — no news; no changes.
- Cities reviewed: **Interlaken** — Iseltwald pier still CHF 5; Jungfraujoch ~CHF 210–240 return consistent with 2026
  guides (CHF 205–261; CHF 10 seat reservation May–Oct); Grindelwald First gondola closed for maintenance
  26 Oct – 27 Nov 2026 (jungfrau.ch) — added to the tip.
  **Vienna** — 48- and 72-hour tickets discontinued 1 Jan 2026; 24-hour €10.20 (€9.70 digital), 7-day €28.90
  (wienerlinien.at) — getAround rewritten. CAT €14.90; line closed 7 Sep 2026 – end Oct 2027, CAT coaches instead
  (cityairporttrain.com) — added. Sisi Museum reopens redesigned 19 Nov 2026 (sisimuseum-hofburg.at) — added to tip.
  Upper Belvedere ~€17 → ~€23 and Kunsthistorisches Museum ~€21 → ~€24 (Vindobona, Jan 2026).
- Unverified / left as is: Schönbrunn Grand Tour (€24–34 across sources; app says ~€30–45); Sisi Museum price after
  reopening; Trümmelbach Falls and Schilthorn 2026 prices; Interlaken/Vienna hotels and halal places not re-checked today.
- Rotation stopped after: int, vie. Next: szg, prg.

## 2026-11-13
- Exchange rates: €1 ≈ A$1.62 (XE/Wise/TradingView ~1.624) and EUR/GBP 0.836 (Trading Economics 13 Nov) — unchanged.
- Entry rules: ETIAS still no date ("not in operation"); UK ETA £20; Türkiye visa-free (Smartraveller "high degree of
  caution", 2 Oct 2026); Russia "Do not travel" (13 Jul 2026). No changes.
- Cities reviewed: **Zurich** — Uetliberg ~CHF 9 → ~CHF 19 return (myswitzerland.com offer from CHF 18.80; 2024 fare
  CHF 18.40); Lindt Home of Chocolate CHF 17 confirmed (2026 guide); airport train ~CHF 7 and Zurich–Lucerne CHF 27
  confirmed. **Lucerne** — Pilatus Golden Round Trip ~CHF 120 → ~CHF 119, about CHF 42 with the Swiss Travel Pass
  (luzern.com package, 2026 guide); 2026 season 11 May – 18 Oct (luzern.com) replaces "May–Nov". Titlis ~CHF 100 →
  ~CHF 102 return from Engelberg (engelberg.ch, myswitzerland.com); Rotair closed 10 Aug – 11 Dec 2026 (one source names
  the new "Titlis Connect" cable car) — added a pointer to titlis.ch.
- Unverified / left as is: Swiss Museum of Transport (resellers CHF 35 entry vs CHF 62 all-day pass); Grossmünster tower
  (~CHF 5); SBB timetable change from 13 Dec 2026 may add a change at Zürich HB for airport–Lucerne trips on weekdays;
  Zurich/Lucerne hotels and halal places not re-checked today.
- Rotation stopped after: zrh, lzn. Next: int, vie.

## 2026-11-12
- Exchange rates: €1 ≈ A$1.62 (XE 1.624, Telexoo 1.624 on 12 Nov; was 1.63). ECB 12 Nov (Central Bank of Malta
  mirror): GBP 0.835 → 0.836, CHF 0.920 → 0.923. Others unchanged.
- Entry rules: ETIAS — still no start date; UK ETA £20 (mandatory since 25 Feb 2026); Türkiye visa-free; Russia
  "Do not travel". No news this week; no changes.
- Cities reviewed: **Berlin** — Deutschlandticket €58 → €63 (since 1 Jan 2026; €66.80 from 1 Jan 2027 — int.bahn.de,
  navit.com); BVG AB single ~€3.80 → €4.00, 24-hour AB ~€10.60 → €11.20 (sbahn.berlin, The Berliner); BER airport
  ABC ticket ~€4.70 → €5.00; Museum Island ~€12 → ~€14 per museum, day pass €24 (2026 guides). Sanssouci €19 (guide).
  **Munich** — MVV zone M single-day ticket ~€9.70 → €10.10 (mvv-muenchen.de, muenchen.de; €10.80 from 2027);
  Neuschwanstein €21 + €2.50 online booking fee (neuschwanstein.de); Nymphenburg ~€15 → €10 palace, combined ticket
  €16–20 by season (schloss.bayern.de 2026 price list, schloss-nymphenburg.de); Residenz €10 confirmed.
- Unverified / left as is: Munich airport S-Bahn fare (guide says ~€13 single, app says ~€14 — official MVV price not
  found); Pergamon Museum status (sources disagree whether 4 or 5 Museum Island museums are open; reopening of part on
  4 Jun 2027 unchanged); Berlin/Munich hotels and halal places not re-checked today.
- Rotation stopped after: ber, muc. Next: zrh and the next file (cities-central.js order).

## 2026-11-11
- Exchange rates: €1 ≈ A$1.63 (Wise 1.628 on 11 Nov) — unchanged. ECB 10 Nov rates (Bank of Lithuania republication):
  CHF 0.916 → 0.920, ISK 136.8 → 137.2, DKK 7.475 unchanged. Others unchanged (11 Nov ECB figures not yet retrieved).
- Entry rules: ETIAS — no start date announced (latest reporting: Commission will name a date "several months" ahead);
  no change. UK ETA — £20, no change. Türkiye — visa-free, no change (Smartraveller level "Exercise a high degree of
  caution", 2 Oct 2026). Russia — "Do not travel" (13 Jul 2026), no change. Serbia "normal safety precautions" (29 Jul),
  Bosnia & Herzegovina "high degree of caution" (31 Jul) — from the Smartraveller Europe list.
- Cities reviewed: **Amsterdam** — Van Gogh Museum ~€22 → ~€25–27 (2026 guides; official page not retrieved);
  Anne Frank House ~€16 → ~€16.50 (several 2026 guides, sold only on annefrank.org); Rijksmuseum ~€25 and Schiphol train
  ~€6 (€6.20) confirmed; Max Brown Canal District still listed by Sircle Collection.
  **Brussels** — Magritte Museum closed Mondays confirmed; Brussels Airport rail supplement is €6.90 (brusselsairport.be),
  total fare to Central left at ~€11 (base fare not confirmed). Route ams|bru: added "from ~€25 booked early" (Eurostar
  from £25 / €25–29; ~1 h 52–1 h 57).
- Unverified / left as is: Atomium price (blogs €17–18 vs a €32.20 figure on atomium.be — check); Hotel Le Dixseptième
  status not found; A'DAM Lookout price; the Great Mosque of Brussels minaret is being partly dismantled for stability
  repairs (Brussels Times, date unclear) — mosque note unchanged; Amsterdam/Brussels halal places not re-checked today.
- Rotation stopped after: ams, bru. Next: ber, muc.

## 2026-11-10
- Exchange rates: €1 ≈ A$1.63 (XE 1.6268, Wise 1.627 on 10 Nov; was 1.62). ECB reference rates of 10 Nov: GBP 0.835,
  CZK 24.34, PLN 4.39, SEK 10.99, NOK 10.62. CHF, HUF, DKK, RON, ISK, TRY kept at the ECB 9 Nov values (10 Nov ECB figures
  not retrieved; market quotes CHF 0.921, HUF 364.3). RSD, MKD, ALL, RUB unchanged from 9 Nov.
- Entry rules: ETIAS — still no official start date (EU site: "not in operation"); no change. UK ETA — no news of a change
  since the £20 fee of 8 Apr 2026; no change. Türkiye — no change. Russia — Smartraveller destinations list shows
  "Do not travel" (updated 13 Jul 2026) and DFAT's Russia page agrees: confirmed, no change.
- Flights, Budapest–Belgrade, Venice: not re-checked today (checked 9 Nov).
- Cities reviewed: **Paris** — CDG/Orly airport ticket €13 → €14 (from 1 Jan 2026, bonjour-ratp.fr / IDF Mobilités);
  taxi fixed fares €56/€65 CDG and €45/€36 Orly, Right/Left Bank (service-public.gouv.fr; Orly upper figure was €44);
  Eiffel Tower €14.80–36.70 (toureiffel.paris); Versailles Passport €25 low / €35 high season for non-EEA visitors
  (en.chateauversailles.fr/2026-ticketing; was "~€21–32"); Louvre €32 and Tuesday closure unchanged. Hôtel Jeanne d'Arc
  Le Marais still well rated (~8.4). Liza still listed at 14 rue de la Banque.
  **Nice** — Musée Matisse ~€15 → ~€10–12 (€10 standard, €12 during the Alex Katz show to 18 Jan 2027), closed Tuesdays
  confirmed; airport taxi €32 fixed fare and €10 airport tram return confirmed; Hôtel Le Grimaldi open all year (4★, 15 rue
  Grimaldi). Route par|nce: fastest ~5 h 42; fares now "from ~€19 on OUIGO or ~€40–60 on TGV INOUI" (was ~€30–60).
- Unverified / left as is: Musée d'Orsay price (sources say €16–18 for non-EU visitors); Sainte-Chapelle (non-EEA rates rose
  12 Jan 2026, exact figure not found; app says ~€20) and Arc de Triomphe rooftop (CMN table €17 vs guides €16/€22, one
  source says the lift is out of service) — check next time. Noura, Avenue Marceau: one listing shows no open days — check
  whether it has closed. Nice mosque (En-Nour) still has no verified street address (it is in the Nice La Plaine area, west
  of the airport). Nice city tram fare (€1.70 per guides; app says ~€2).
- Rotation stopped after: par, nce. Next: ams, bru.

## 2026-11-09
- Exchange rates: €1 ≈ A$1.62 (XE 1.6215, Wise 1.621, Bloomberg 1.621 on 9 Nov; was 1.60). Per €1, ECB reference
  rates of 9 Nov: GBP 0.834, CHF 0.916, CZK 24.37, DKK 7.475, HUF 363.0, PLN 4.38, RON 5.34, NOK 10.53 (was 11.26),
  ISK 136.8 (was 144), TRY 56.1 (was 53.5). SEK 11.01 (market, 9 Nov), RSD 117.6 (NBS middle rate 9 Nov), MKD 61.5 (XE
  9 Nov), ALL 90.6 (market 5 Nov; was 98), RUB 91.3 (market 8 Nov; ECB suspended its rouble rate). All mid-2026 values now replaced.
- Entry rules: ETIAS still has no official start date (Commission dropped the Q4 2026 target; ABTA 13 Oct: "no official
  launch date") — app wording changed from "now expected in 2027" to "no new start date announced (widely expected in 2027)"
  in Before you go. UK ETA £20 confirmed by several 2026 sources (GOV.UK page itself not retrieved). Türkiye visa-free for
  Australians, 90 days in 180, since 17 Apr 2026 — now confirmed on Smartraveller. Russia: Smartraveller page snippet not
  conclusive; secondary sources still say "Do not travel" — left unchanged.
- Flights: Qantas Sydney–London nonstop still October 2027 (announced June 2026; sales open Feb 2027). No change.
- Budapest–Belgrade high-speed line: still no passenger service confirmed (Hungarian side testing) — no change.
  Venice 2027 access-fee dates (press: 72 days, 26 Mar – 15 Aug 2027) not yet on cda.veneziaunica.it — no change.
- Edinburgh 5% visitor levy (since 24 Jul 2026, first 5 nights) added to the City fees line in app.js (edinburgh.gov.uk, VisitScotland).
- Cities reviewed: **London** — bus fare £1.75 → £1.85 from 1 Nov 2026 (london.gov.uk fares paper); Tower of London
  ~£35 → ~£38 (hrp.org.uk); Westminster Abbey ~£30 → ~£32 (westminster-abbey.org); London Eye "from ~£29 online"
  (londoneye.com); WB Studio Tour ~£55 → ~£58 (2026 guides citing wbstudiotour.co.uk); Windsor £32 and Tue/Wed closures
  confirmed; Zones 1–2 cap £8.90 confirmed. Tayyabs, Lahore Kebab House: open (2026 reviews). Hyatt Regency The Churchill
  operating. **Edinburgh** — Castle ~£21 → ~£23.50 online (Oct 2026, citing edinburghcastle.scot); Holyroodhouse
  ~£21 → ~£22 online (rct.uk); airport tram £7.90 (fare frozen 2026), city tram £2.40; Elephant House reopened Dec 2025
  (note updated); Mosque Kitchen and Kebab Mahal open (2026 reviews); Radisson Collection Royal Mile well rated.
  Route lon|edi: added fastest ~4 h 05 and Lumo from ~£20.
- Unverified / left as is: Maroush (Edgware Road) — one listing says the original branch closed permanently, others list
  Maroush Deli/Express on Edgware Road; check next time. Real Mary King's Close price (sources say £21–25). Lothian bus
  single fare. Hotel prices for London/Edinburgh not re-checked against live rates.
- Rotation stopped after: lon, edi. Next: par, nce.

## 2026-11-05 — baseline
- Exchange rates: €1 ≈ A$1.60 (ECB-based 1.606, Wise 1.603, MTFX 1.602 on 4 Nov 2026; was 1.64 from mid-2026).
  Per €1 from the ECB reference rates of 3–4 Nov 2026: GBP 0.834, CHF 0.919, CZK 24.34, DKK 7.47, HUF 364.4,
  PLN 4.42, RON 5.34. **Not re-verified (still mid-2026 values):** SEK 11.07, NOK 11.26, ISK 144, RSD 117.2,
  MKD 61.6, ALL 98, TRY 53.5, RUB 92 — check these first next week.
- Entry rules (checked 2–3 Nov 2026): EES fully live since 10 Apr 2026; ETIAS not running, now expected 2027;
  UK ETA £20 since 8 Apr 2026 (secondary sources — confirm on GOV.UK); Türkiye visa-free for Australians since
  17 Apr 2026 (secondary sources — confirm on Smartraveller); Russia: Smartraveller "Do not travel"; Australians
  not eligible for Russia's e-visa; Bulgaria on the euro since 1 Jan 2026.
- Prices checked: Louvre €32 for non-EEA visitors (from 14 Jan 2026); Trevi Fountain basin €2 (from 2 Feb 2026);
  Acropolis €30 (Apr–Oct); Sagrada Família ~€26 / €36 with towers; Venice access fee ran 3 Apr – 26 Jul 2026.
- Flights: no Sydney–Europe nonstop; Qantas Sydney–London nonstop announced for October 2027.
- Pergamon Museum (Berlin) partly reopens 4 June 2027. Budapest–Belgrade high-speed passenger service not
  confirmed running.
- Hotel picks (168) and coordinates are from the initial build and approximate (within a block or two);
  ratings not individually re-checked yet.
- City rotation for items 5–9 starts next week with: lon, edi, par, nce, ams, bru, ber, muc, zrh (order of the
  `cities-*.js` files).
