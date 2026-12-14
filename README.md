# Deadlock Matchup & Duo Matrix — v1.1 (EN / DE)

A single-file tactical companion and matchup matrix designed for a second monitor during Deadlock **Street Brawl**, **Standard**, and **Ranked** matches. Covers **all 44 heroes** with live data from `api.deadlock-api.com` (heroes, shop item icons, and 14-day analytics) plus a built-in Dec 2026 / Patch 11-29 fallback snapshot. Available in **English** and **German**.

*Ein kompakter Single-File-Taktikbegleiter samt Matchup-Matrix für den Zweitmonitor während **Street Brawl**-, **Standard**- und **Ranked**-Matches in Deadlock. Deckt **alle 44 Helden** mit Live-Daten über `api.deadlock-api.com` (Helden, Shop-Item-Icons und 14-Tage-Statistiken) sowie einem integrierten Fallback-Snapshot (Stand: Dez 2026 / Patch 11-29) ab. Verfügbar auf **Englisch** und **Deutsch**.*

---

## Live Demos

* 🇬🇧 **English:** https://propellian.github.io/Deadlock-Matchup-Matrix/
* 🇩🇪 **Deutsch:** https://propellian.github.io/Deadlock-Matchup-Matrix/de.html

---

## What's New in v1.1 / Neu in v1.1

* **Authentic Deadlock "Cursed Apple" & Shop UI:** Redesigned in Deadlock's occult noir and weathered brass aesthetic with official lane colors (**York**, **Broadway**, **Greenwich**) and shop category styling (**Weapon**, **Vitality**, **Spirit**).  
  *(Authentisches Deadlock-Design im Occult-Noir- & Messing-Stil mit originalen Lane-Farben und Shop-Kategorien.)*
* **Step 0–4 Match Flow:** Guided flow matching the in-game order (**Street Brawl 4v4** → **Standard 6v6** → **Ranked 6v6**) with instant keyboard shortcuts and session memory.  
  *(Geführter 0–4-Ablauf in Spiel-Reihenfolge mit Tastenkürzeln und Sitzungsspeicher.)*
* **3-Lane Swap Advisor Mini-Map:** Enter your lane opponents on the zipline and instantly see if swapping to **York**, **Broadway**, or **Greenwich** gives a `>= +1.5%` win-rate edge.  
  *(3-Lane-Wechselberater mit Mini-Map für sofortige Swap-Empfehlungen auf der Zipline.)*
* **Live Lane Card (Combat HUD):** 3-phase Counter-Item Buy Timeline (*Early* → *Mid* → *Late*) with live shop icons, `Dual / Multi-Counter` prioritization, click-to-check `✓` tracking, Roam Threat alerts, and **Opponent Combat Cards** (**`F`-Key Parry priority**, **Main Threat**, **Kill Window**).  
  *(Live-Kampfkarte mit 3-Phasen-Kaufzeitleiste, Roam-Warnungen und Gegner-Karten für Parry `F`, Hauptgefahr & Kill-Fenster.)*
* **High-Contrast Readability & UI Zoom (`A-` / `A+`):** Enlarged `40–56px` hero/item icons, crisp typography, and persistent `85%–130%` scaling.  
  *(Größere Icons & Schriften, höherer Kontrast und speicherbarer UI-Zoom.)*

---

## Features (English)

* **Step 0–4 Guided Companion:** Mode selection (`1`/`2`/`3`/`Enter`), role-grouped & favorite Hero Picker, 3-Lane Zipline Check (or 4v4 Street Brawl Arena), pre-wave Lane Confirmation, and clutter-free Live Lane Card.
* **All 44 Heroes Selectable:** Dynamic synergy and matchup calculations for every hero in the roster.
* **Classic 44-Hero Matrix View:** Accessible anytime from the top bar with a zero-scroll 2-column Green / Yellow / Red overview (`~20:15` / `1720×1440` fit).
* **Live API Sync + Offline Fallback:** Fetches `api.deadlock-api.com` hero portraits, item icons, and stats with `localStorage` caching and a manual sync button.
* **Ranked / Standard / Brawl & WR% / Δ EXP Toggles:** Switch queues and toggle raw win rates vs. Statlocker-style delta over expected win rate.
* **Interactive 2v2 Tracker & Right-Click Hero Modal:** Pin allies and opponents with left-click in the matrix or right-click any hero for full meta stats, phased shop counters, and Parry (`F`) advice.

---

## Funktionen (Deutsch)

* **Geführter 0–4 Match-Begleiter:** Moduswahl (`1`/`2`/`3`/`Enter`), Heldenwahl nach Rolle inkl. Favoriten, 3-Lane-Zipline-Check (bzw. 4v4-Street-Brawl-Arena), finale Lane-Bestätigung vor Welle 1 und übersichtliche Live-Kampfkarte.
* **Alle 44 Helden auswählbar:** Dynamische Synergie- und Matchup-Berechnung für jeden verfügbaren Helden.
* **Klassische 44-Helden-Matrix:** Jederzeit über die obere Leiste erreichbar als kompakte 2-Spalten-Ampelansicht ohne Scrollen (`~20:15` / `1720×1440`).
* **Live-API-Sync + Offline-Fallback:** Lädt Helden-Portraits, Shop-Item-Icons und aktuelle Statistiken von `api.deadlock-api.com` mit `localStorage`-Cache und manuellem Refresh.
* **Modus- & Metrik-Umschalter (`WR%` / `Δ EXP`):** Wechsel zwischen Street Brawl, Standard und Ranked sowie zwischen Roh-Winrate und Statlocker-Delta.
* **Interaktiver 2v2-Tracker & Rechtsklick-Modal:** Pinne Partner und Gegner per Linksklick in der Matrix oder öffne per Rechtsklick alle Meta-Werte, Shop-Counter und Parry-Tipps (`Taste F`).

---

## Keyboard Shortcuts / Tastenkürzel

| Screen / Ansicht | Key / Taste | Action / Funktion |
|---|---|---|
| **0 · Mode / Modus** | `1` / `2` / `3` | Pick **Street Brawl** / **Standard** / **Ranked** |
| **0 · Mode / Modus** | `Enter` | Continue with last used mode / Letzten Modus starten |
| **1 · Hero / Held** | Type + `Enter` | Filter & lock top hero / Held filtern & direkt wählen |
| **2 · Lanes / Check** | Type + `Enter` | Fill active slot (auto-advances) / Aktiven Slot füllen |
| **2 & 3 · Slots** | `Tab` | Cycle active slot / Zum nächsten Slot springen |
| **3 · Confirm** | `Enter` | Open Live Card (empty search) / Live-Karte öffnen |
| **Global** | `Esc` | Close modal or clear search / Modal schließen oder Suche leeren |

---

## Run Locally / Lokal starten

Download `index.html` (English) or `de.html` (German) and open the file directly in any modern browser—no build step, Node.js, or local server required.

*Lade einfach `index.html` (Englisch) oder `de.html` (Deutsch) herunter und öffne die Datei direkt im Browser – es sind kein Build-Schritt, kein Node.js und kein lokaler Server nötig.*

---

## Credits & Disclaimer

* **Data & Assets:** [Deadlock API](https://deadlock-api.com/), [Statlocker](https://statlocker.gg/), and [Deadlock Wiki](https://deadlock.wiki/).
* **Disclaimer:** Unofficial community fan tool. Deadlock and all related hero names, item names, and assets are trademarks of Valve Corporation.
