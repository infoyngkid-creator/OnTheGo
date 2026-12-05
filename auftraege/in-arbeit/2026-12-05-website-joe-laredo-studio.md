---
titel: Website Joe Laredo Studio (Mixing, Mastering, A&R – Verkaufsseite)
erstellt: 2026-12-05
von: cloud
status: in-arbeit
ort: egal   # egal | lokal | cloud
---

## Auftrag
Statische Verkaufs-Website nach CLAUDE_CODE_SPEC: Pakete ansehen, per Stripe Payment Links zahlen, Termine über Cal.com buchen.
Astro + Tailwind, Hosting Cloudflare Pages. Repo: https://github.com/infoyngkid-creator/joelaredowebsite
(nicht das EPK-Repo joe-laredo-movies).

## Fortschritt
- 2026-12-05 Phasen A–C fertig, gepusht auf Branch `claude/joe-laredo-studio-bx44eh` (noch nicht main).
  Build fehlerfrei, `astro check` 0 Fehler, Lighthouse mobil: Performance 100, Accessibility 100, SEO 100.
  A/B-Player getestet (Wechsel Roh/Fertig behält Position, nur eine Hörprobe spielt gleichzeitig).
- Basement Grotesque nicht ladbar (Download blockiert) → Inter lokal als Fallback.
- 2026-12-05 Redesign nach Feedback („zu KI-mäßig“): Tape-Deck-Player (3D, Kassetten-Regal, Spulen, echte VU-Pegel, Roh/Fertig-Monitor),
  neue Typo (Archivo extra-breit, Permanent Marker, Plex Mono), Kreppband-Labels, Preisliste auf Papier, Laufband. Lighthouse mobil 100/100/100/100.
  Hinweis: Hörproben als 30–60-s-Ausschnitte liefern (Deck lädt Datei komplett). iPhone-Test steht noch aus.
- 2026-12-05 HQ-Pass: 3D-Kassette im Hero (Scheinwerfer, Staub, Maus/Scroll), Gold-Foil, Scroll-Reveals, Deck mit Holzmaserung/Schrauben/Glow.
  Hero-Video jetzt optional (site.heroVideo). Lighthouse mobil weiter 100/100/100/100.
- 2026-12-05 Auf Wunsch von Lars auf `main` (joelaredowebsite) gepusht. noindex/robots-Sperre aktiv bis `launchReady: true`.
  Live-Schaltung: Lars verbindet Repo in Cloudflare Pages (Anleitung im README).
- 2026-12-05 LIVE als Cloudflare Worker: https://joe-laredo-studio.info-yngkid.workers.dev (erster Build ok).
  wrangler.jsonc + Canonical-Fix auf main (b004a7d), Build hängt wegen Cloudflare-Störung „Workers Builds degraded“.
  Lars wollte keinen API-Token für Direkt-Deploy → bei Bedarf Build in Cloudflare abbrechen + Retry.
- NÄCHSTER SCHRITT: Lars liefert Links/Daten (siehe unten), dann Phase D (Branch → main, Cloudflare Pages) nur mit OK.

## Offen bei Lars
- [ ] 4 Stripe Payment Links (Mastering, Mixing, Mix+Master, EP) → `src/data/services.ts`
- [ ] Cal.com-Konto + Events session-60, song-check, release-plan, erstcall → dann `calActive: true` in `src/data/site.ts`
- [ ] Impressum-Daten (Name, Anschrift, E-Mail) → `src/data/site.ts`
- [ ] Datenschutz, AGB, Widerruf aus Generator/Anwalt
- [ ] 3 echte Vorher/Nachher-Hörproben (mit Erlaubnis), Foto, Hero-Video
- [ ] Texte A&R + Über mich final, FAQ prüfen
- [ ] Domain, Studio-Mail (aktuell joe.laredo@outlook.com), Basement-Grotesque-Datei

## Ergebnis
