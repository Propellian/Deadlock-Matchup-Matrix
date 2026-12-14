# Deadlock Tactical Companion & Matchup Matrix — v1.1 (EN / DE)

A single-file second-monitor tactical companion and 44-hero matchup matrix for **Deadlock**. Pick your match mode (**Street Brawl 4v4**, **Standard 6v6**, or **Ranked 6v6**), check if you should swap lanes on the zipline, and keep a clean live combat HUD open with phased counter-items and `F`-key parry timings. Powered by live `api.deadlock-api.com` data with a built-in Dec 2026 / Patch 11-29 fallback snapshot.

> 🇬🇧 **Live App (English):** https://propellian.github.io/Deadlock-Matchup-Matrix/  
> 🇩🇪 **Live-App (Deutsch):** https://propellian.github.io/Deadlock-Matchup-Matrix/de.html  
> ⬇️ [Zur deutschen Version springen](#-deadlock-taktik-begleiter--matchup-matrix--v11-deutsch)

---

## 🎮 Supported Match Modes (v1.1)

| # | Mode | Format | How the Companion Adapts |
|---|---|---|---|
| `1` | **Street Brawl** | 4v4 • Best of 5 • Single Arena | Uses Brawl-adjusted hero stats & skips the 3-lane swap step — goes straight from the 4v4 enemy setup to your Brawl Combat HUD. |
| `2` | **Standard** | 6v6 • 3 Lanes • Unranked | Uses Unranked stats with the full **York / Broadway / Greenwich** 3-Lane Swap Advisor and 2v2 lane tracker. |
| `3` | **Ranked** | 6v6 • 3 Lanes • Competitive | Uses Ranked stats, highlights **High-Ban threats (`>= 10%`)**, and powers the 3-Lane Swap Advisor for competitive climb. |

---

## ✨ What's New in v1.1

* **Authentic Deadlock "Cursed Apple" & Shop UI:** Redesigned in Deadlock's 1930s occult noir and weathered brass look with official lane colors (**York**, **Broadway**, **Greenwich**) and shop category styling (**Weapon**, **Vitality**, **Spirit**).
* **Step 0–4 Guided Match Flow:**
  * **0 · Mode Selector:** In-game order (**Street Brawl** → **Standard** → **Ranked**) with `1` / `2` / `3` / `Enter` shortcuts and a **"Resume Last Match"** button.
  * **1 · Hero Picker:** Role-grouped & A–Z grid with a **Favorites & Recently Played** strip and instant type-to-pick (`ve` + `Enter`).
  * **2 · Zipline Check & 3-Lane Swap Advisor:** Enter your current lane opponents first; an inline **3-Lane Mini-Map** compares **York**, **Broadway**, and **Greenwich** and draws a swap arrow whenever another lane offers a `>= +1.5%` win-rate edge (or opens the **4v4 Arena Setup** in Street Brawl).
  * **3 · Final Lane Confirmation:** Adjust your partner or lane opponents in 1 click after swapping lanes before Wave 1.
  * **4 · Live Lane Card (Combat HUD):** Oversized **Advantage / Even / Danger** verdict, **Roam Threat** alerts from other lanes, a **3-Phase Counter-Item Buy Timeline** (*Early 500–1,250* → *Mid 1,250–3,000* → *Late 6,000+*) with live shop icons, `Dual / Multi-Counter` priority, and click-to-check `✓` tracking, plus **Opponent Combat Cards** (**`F`-Key Parry priority**, **Main Threat**, **Kill Window**).
* **High-Contrast Readability & Top Bar Controls:** Enlarged `40–56px` hero/item icons, crisp typography, **`A-` / `A+` UI Zoom (`85%–130%`)**, **`WR%` / `Δ EXP`** toggle, manual **Live API Sync**, **`DE` / `EN`** switcher, and **New Match** reset.
* **Classic 44-Hero Matrix View:** Accessible anytime from the top bar with a zero-scroll 2-column Green / Yellow / Red overview, left-click 2v2 lane pinning, and right-click tactical hero modal.

---

## ⌨️ Keyboard Shortcuts

| Screen | Key | Action |
|---|---|---|
| **0 · Mode** | `1` / `2` / `3` | Select **Street Brawl** / **Standard** / **Ranked** |
| **0 · Mode** | `Enter` | Continue with last used mode |
| **1 · My Hero** | Type letters + `Enter` | Filter & lock top matching hero |
| **2 · Lane Check** | Type letters + `Enter` | Assign hero to active slot (auto-advances) |
| **2 & 3 · Slots** | `Tab` | Cycle active ally/enemy slot |
| **3 · Confirm** | `Enter` | Open Live Lane Card (when search is empty) |
| **Anywhere** | `Esc` | Close modal or clear active search |

---

## 🚀 Run Locally

Download `index.html` (English) or `de.html` (German) and open the file directly in any modern browser—no build step, Node.js, or local server required.

---

## 📊 Credits & Disclaimer

* **Data & Assets:** [Deadlock API](https://deadlock-api.com/), [Statlocker](https://statlocker.gg/), and [Deadlock Wiki](https://deadlock.wiki/).
* **Disclaimer:** Unofficial community fan tool. Deadlock and all related hero names, item names, and assets are trademarks of Valve Corporation.

---

## 🇩🇪 Deadlock Taktik-Begleiter & Matchup-Matrix — v1.1 (Deutsch)

Ein kompakter Single-File-Taktikbegleiter samt 44-Helden-Matchup-Matrix für den Zweitmonitor in **Deadlock**. Wähle deinen Spielmodus (**Street Brawl 4v4**, **Standard 6v6** oder **Ranked 6v6**), prüfe auf der Zipline sofort, ob sich ein Lane-Wechsel lohnt, und behalte im Gefecht eine übersichtliche Live-Karte mit Counter-Items und `F`-Parry-Hinweisen im Blick. Lädt Live-Daten von `api.deadlock-api.com` inklusive integriertem Fallback-Snapshot (Stand: Dez 2026 / Patch 11-29).

* 🇩🇪 **Live-App (Deutsch):** https://propellian.github.io/Deadlock-Matchup-Matrix/de.html  
* 🇬🇧 **Live App (English):** https://propellian.github.io/Deadlock-Matchup-Matrix/

### 🎮 Unterstützte Spielmodi (v1.1)

| # | Modus | Format | Verhalten des Begleiters |
|---|---|---|---|
| `1` | **Street Brawl** | 4v4 • Best of 5 • Einzel-Arena | Nutzt Brawl-Werte und überspringt den 3-Lane-Wechsel – geht direkt vom 4v4-Setup in die Arena-Kampfkarte. |
| `2` | **Standard** | 6v6 • 3 Lanes • Normal | Nutzt Unranked-Werte samt **York / Broadway / Greenwich** 3-Lane-Wechselberater und 2v2-Tracker. |
| `3` | **Ranked** | 6v6 • 3 Lanes • Wettbewerb | Nutzt Ranked-Werte, markiert **Ban-Gefahren (`>= 10 %`)** und berechnet den optimalen 3-Lane-Wechsel. |

### ✨ Neu in Version 1.1

* **Authentisches Deadlock-Design („Cursed Apple“ & Shop-UI):** Neu gestaltet im Occult-Noir- und Messing-Stil von Deadlock mit originalen Lane-Farben (**York** Gelb, **Broadway** Blau, **Greenwich** Grün) und Shop-Kategorien (**Weapon**, **Vitality**, **Spirit**).
* **Geführter 0–4 Match-Ablauf:**
  * **0 · Modus-Startfenster:** In Spiel-Reihenfolge (**Street Brawl** → **Standard** → **Ranked**) per Taste `1` / `2` / `3` oder `Enter`, inklusive **„Letztes Match fortsetzen“**.
  * **1 · Mein Held:** Gruppiert nach Rolle oder `A–Z`, mit **Favoriten- & Zuletzt-gespielt-Leiste** und Sofort-Tippauswahl (`ve` + `Enter`).
  * **2 · Zipline-Check & 3-Lane-Wechselberater:** Trage zuerst deine Lane-Gegner ein – eine **3-Lane-Mini-Map** vergleicht **York**, **Broadway** und **Greenwich** live und zeigt einen Wechselpfeil, sobald eine andere Lane mindestens `+1,5 %` Vorteil verspricht (im Street Brawl stattdessen kompaktes **4v4-Team-Setup**).
  * **3 · Finale Lane bestätigen:** Nach einem Lane-Wechsel Partner und Gegner vor Welle 1 mit einem Klick anpassen.
  * **4 · Live-Karte (Kampf-HUD):** Großes **Vorteil / Ausgeglichen / Gefahr**-Urteil, **Roam-Warnungen** von Nachbar-Lanes, eine **3-Phasen-Kaufzeitleiste** (*Frühphase 500–1.250* → *Mid-Game 1.250–3.000* → *Late-Game 6.000+*) mit echten Shop-Icons, `Doppel-/Multi-Counter`-Priorisierung und Abhak-Funktion (`✓`) sowie **Gegner-Kampfkarten** (**`Taste F` Parry-Priorität**, **Hauptgefahr**, **Kill-Fenster**).
* **Bessere Lesbarkeit & Steuerleiste:** Große `40–56 px` Helden-/Item-Icons, klarer Kontrast, **`A-` / `A+` UI-Zoom (`85 %–130 %`)**, **`WR%` / `Δ EXP`**-Umschalter, manueller **Live-API-Sync**, **`DE` / `EN`**-Sprachwechsel und **Neues Match**-Reset.
* **Klassische 44-Helden-Matrix:** Jederzeit oben aufrufbar als kompakte 2-Spalten-Ampelübersicht ohne Scrollen – inklusive Linksklick-2v2-Pinning und Rechtsklick-Detailfenster.

### ⌨️ Tastenkürzel

| Ansicht | Taste | Funktion |
|---|---|---|
| **0 · Modus** | `1` / `2` / `3` | **Street Brawl** / **Standard** / **Ranked** wählen |
| **0 · Modus** | `Enter` | Zuletzt genutzten Modus starten |
| **1 · Mein Held** | Buchstaben + `Enter` | Held filtern & direkt übernehmen |
| **2 · Lane-Check** | Buchstaben + `Enter` | Held in aktiven Slot eintragen (springt weiter) |
| **2 & 3 · Slots** | `Tab` | Zum nächsten Slot wechseln |
| **3 · Bestätigen** | `Enter` | Live-Karte öffnen (bei leerem Suchfeld) |
| **Überall** | `Esc` | Detailfenster schließen oder Suche leeren |

### 🚀 Lokal starten

Lade einfach `index.html` (Englisch) oder `de.html` (Deutsch) herunter und öffne die Datei direkt im Browser – es sind kein Build-Schritt, kein Node.js und kein lokaler Server nötig.
