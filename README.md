# Deadlock Matchup & Duo Matrix (EN / DE)

A zero-scroll, single-file cheat sheet designed for a second monitor during Deadlock Ranked draft and laning phase. Covers **all 44 heroes** with live data from `api.deadlock-api.com` and a built-in Dec 2026 / Patch 11-29 fallback snapshot. Available in **English** and **German**.

*Eine kompakte Single-File-Übersicht ohne Scrollen für den Zweitmonitor während der Ranked-Draft- und Laning-Phase in Deadlock. Deckt **alle 44 Helden** mit Live-Daten über `api.deadlock-api.com` und einem integrierten Fallback-Snapshot (Stand: Dez 2026 / Patch 11-29) ab. Verfügbar auf **Englisch** und **Deutsch**.*

---

## Live Demos
* 🇬🇧 **[Open English Dashboard (`index.html`)](https://Propellian.github.io/Deadlock-Matchup-Matrix/)**
* 🇩🇪 **[Deutsches Dashboard öffnen (`de.html`)](https://Propellian.github.io/Deadlock-Matchup-Matrix/de.html)**

---

## Features (English)
* **All 44 Heroes Selectable:** Pick your hero from the top dropdown (`A–Z`) and the entire Duo & Enemy matrix updates immediately.
* **Zero-Scroll 2-Column Layout:** Duo Lane Synergies on the left, Enemy Matchups on the right—dynamically split into relative Green / Yellow / Red tiers so no category is ever empty. Designed to fit a ~20:15 / half-ultrawide window (e.g. `1720×1440`) without scrolling.
* **Live API Sync + Offline Fallback:** Fetches fresh hero portraits, win rates, synergies, and counters from `api.deadlock-api.com` (cached for 30 minutes in `localStorage`, plus a manual refresh button).
* **Ranked / All Modes & `WR%` / `Δ EXP` Toggles:** Switch between raw win rate and Statlocker-style **Vs Expected (`Δ EXP`)** to spot genuine synergies and counters rather than just overall S-tier strength.
* **Interactive 2v2 Lane Tracker (Left-Click):** Left-click 1 ally on the left and up to 2 lane enemies on the right. The bottom bar calculates a live lane verdict (`ADVANTAGE` / `EVEN` / `DANGER`) and recommends priority **Counter Items**.
* **Quick Counter Card (Right-Click):** Right-click any hero card to inspect their Meta Tier, Pick/Ban rate (with a `HIGH BAN` alert), recommended Counter Items, quick matchup tip, and a 1-click button to switch focus to that hero.

## Funktionen (Deutsch)
* **Alle 44 Helden auswählbar:** Wähle deinen Helden oben im Dropdown (`A–Z`), und die gesamte Duo- & Gegner-Matrix passt sich sofort an.
* **Zero-Scroll 2-Spalten-Layout:** Lane-Partner links, Gegner-Matchups rechts – dynamisch in relative Grün-/Gelb-/Rot-Stufen unterteilt, damit keine Kategorie leer bleibt. Optimiert für ein ~20:15-Fenster bzw. eine Ultrawide-Bildschirmhälfte (z. B. `1720×1440`) ohne Scrollen.
* **Live-API-Sync + Offline-Fallback:** Lädt aktuelle Helden-Icons, Win-Rates, Synergien und Counter von `api.deadlock-api.com` (30 Minuten im `localStorage` zwischengespeichert, inklusive manuellem Refresh-Button).
* **Ranked / All-Modes & `WR%` / `Δ EXP` Umschalter:** Wechsle zwischen Roh-Winrate und dem Statlocker-Delta **Vs Expected (`Δ EXP`)**, um echte Synergien und Counter statt bloßer S-Tier-Stärke zu erkennen.
* **Interaktiver 2v2-Lane-Tracker (Linksklick):** Klicke links deinen Lane-Partner und rechts bis zu 2 Gegner an. Unten erscheint sofort die Lane-Bewertung (`VORTEIL` / `EVEN` / `GEFAHR`) samt passenden **Counter-Items**.
* **Taktik-Modal (Rechtsklick):** Rechtsklick auf eine Heldenkarte zeigt Meta-Tier, Pick-/Ban-Rate (mit Ban-Warnung), empfohlene Counter-Items, Spieltipp und einen Schnellwechsel-Button.

---

## Run Locally / Lokal starten
Download `index.html` (EN) or `de.html` (DE) and open the file in any modern browser—no build step, server, or dependencies required.

*Lade `index.html` (EN) oder `de.html` (DE) herunter und öffne die Datei per Doppelklick im Browser – komplett lokal, ohne Installation oder Server.*

## Credits & Disclaimer
* Matchup & hero data powered by [Deadlock API](https://deadlock-api.com/) and [Statlocker](https://statlocker.gg/).
* Not affiliated with or endorsed by Valve Corporation. Deadlock and all hero names/assets are trademarks of Valve Corporation.
