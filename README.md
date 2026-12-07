# Kakeibō (家計簿) — Mindful Personal Finance & Budget App (Web & Android)

A privacy-first, offline-capable personal finance and budget tracking application inspired by the traditional Japanese **Kakeibō** method (Hani Motoko, 1904). Built as a Progressive Web App (PWA) and packaged for **Android (Trusted Web Activity / Google Play)**.

> **Current Status:** Currently undergoing a **14-day closed testing phase** on Android (Google Play) to validate day-to-day usability, offline reliability, and multi-device responsiveness prior to full public release.

---

## Key Features

### 1. The Kakeibō Monthly Equation & Daily Safe-to-Spend Pace
- **Sanctuarized Savings First:** Calculates true disposable spending capacity upfront:
  $$\text{Available Budget} = \text{Net Income} - \text{Fixed Bills} - \text{Protected Savings}$$
- **Real-Time Daily Allowance:** Dynamically computes the recommended daily spending pace based on remaining budget and remaining days in the current month.
- **Month-to-Month Carryover:** Automatically carries over recurring income, fixed expenses, and savings targets when navigating to a new month.

### 2. Four-Pillar Mindful Expense Tracking
- Categorizes variable expenses across the four core Kakeibō pillars:
  - **Needs** (*Besoins* — food, health, transport)
  - **Wants** (*Envies* — dining out, shopping, leisure)
  - **Culture** (*Culture* — books, museums, courses)
  - **Unexpected** (*Imprévus* — gifts, repairs, emergencies)
- Real-time segmented breakdown bar and percentage distribution across pillars, paired with a searchable/filterable expense ledger.

### 3. Monthly Introspective Review
- Built-in end-of-month reflection prompts to evaluate spending satisfaction and identify behavioral adjustments for the following month.

### 4. Global Accessibility & Local-First Privacy
- **9 Languages Supported:** French, English, Japanese, Spanish, German, Portuguese, Chinese, Arabic (with full RTL layout support), and Thai.
- **14 Currencies Supported:** EUR, USD, GBP, CHF, CAD, AUD, NZD, JPY, CNY, AED, SAR, MAD, THB, BRL with locale-aware formatting.
- **100% Local-First Architecture:** All budgets, expenses, and reflections are stored locally on the user's device via `localStorage`—no account creation, no tracking cookies, and no external database required.
- **Offline Support & Android TWA Integration:** Powered by a custom Service Worker (`sw.js`) for offline caching and Digital Asset Links (`/.well-known/assetlinks.json`) for seamless Android Trusted Web Activity verification.

---

## Tech Stack & Architecture

- **Frontend:** Semantic HTML5, Vanilla JavaScript (ES6+), Tailwind CSS, Plus Jakarta Sans typography
- **PWA & Offline Engine:** Custom Service Worker (`sw.js`) with cache versioning and network-first HTML / cache-first asset strategies, Web App Manifest (`manifest.json`)
- **Android Packaging:** Trusted Web Activity (TWA) configured for Google Play (`io.github.roseline_hm.twa`) with Digital Asset Links (`assetlinks.json`)
- **Hosting & Compliance:** GitHub Pages deployment with dedicated multilingual/GDPR-aligned privacy policy (`privacy.html`) and optional Pro waitlist integration

---

## Project Structure

```text
├── index.html                  # Main single-page application (UI, i18n engine, state & storage logic)
├── sw.js                       # Service Worker for offline caching and asset management
├── manifest.json               # PWA manifest (icons, theme color, display mode)
├── privacy.html                # Privacy policy page (Web & Google Play compliance)
├── _config.yml                 # GitHub Pages configuration (includes .well-known directory)
└── .well-known/
    └── assetlinks.json         # Android Digital Asset Links verification for Google Play TWA
