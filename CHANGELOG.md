# Changelog — Welding-Mobile

Format: [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added
- Projekt utworzony jako kopia `Welding-PN-Website/index.html` (stan roboczy z 2026-11-27).
- Język CZ (przycisk w lang-switch, `html lang="cs"`); PL jako domyślny.
- JSON-LD `LocalBusiness` z `areaServed` (Lewin Kłodzki, powiat kłodzki), bez adresu ulicy.
- `docs/hero-notes.json` (pusta lista), żeby nie było 404 przy ładowaniu.

### Changed
- Godziny pracy: dodana sobota 09:00–15:00 (praca i telefon) — status w hero, alert, lokalizacja,
  kontakt, stopka, JSON-LD `openingHoursSpecification`.
- Treść przepisana pod spawanie mobilne (PL/EN/DE/CZ); Location = obszar działania.
- 8 kart usług zostaje; „Dojazd do klienta” zastąpiony kartą „Rolnictwo i firmy”,
  „Metaloplastyka” → „Bramy i balustrady”. MIG/MAG tylko jako wzmianka we wstępie usług.
- h2 sekcji = etykieta `nav.*` (bez numeracji, podtytułów i `italic-em`).
- Komunikaty formularza przetłumaczone; tekst zapasowy w HTML po polsku.
- Meta/OG/Twitter po polsku, +48 i PLN jako placeholdery.

### Removed
- Sekcja Advisory (sekcja, nav, stopka, klucze i18n), nieużywany blok `about`,
  stacjonarny numer warsztatu, og:image/canonical wskazujące na domenę UK.
