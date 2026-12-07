# Kakeibō (家計簿) — Mindful Personal Finance & Budget App (Web, PWA & Android WebView)

A privacy-first personal finance and budget tracking application inspired by the traditional Japanese **Kakeibō** method (Hani Motoko, 1904), built as a Progressive Web App (PWA) and wrapped in a native **Android (`WebView`)** client (`io.github.roseline_hm.kakeibo.lite`) for Google Play testing.

> **Current Status:** Currently undergoing a **14-day testing phase** on Android to validate day-to-day usability, offline/network handling, CSV export/import, and multi-device responsiveness prior to full release.

---

## Key Features

### 1. The Kakeibō Monthly Equation & Daily Safe-to-Spend Pace
- **Sanctuarized Savings First:** Calculates disposable spending capacity upfront:
  $$\text{Available Budget} = \text{Net Income} - \text{Fixed Bills} - \text{Protected Savings}$$
- **Real-Time Daily Allowance:** Dynamically computes the recommended daily spending pace based on remaining budget and remaining days in the current month.
- **Month-to-Month Carryover:** Carries over recurring income, fixed expenses, and savings targets when navigating across months.

### 2. Four-Pillar Mindful Expense Tracking & Introspective Review
- Categorizes variable expenses across **Needs** (*Besoins*), **Wants** (*Envies*), **Culture** (*Culture*), and **Unexpected** (*Imprévus*) with a real-time segmented bar, percentage breakdown, filtering, and item editing/deletion.
- Includes monthly reflection prompts to review satisfying expenses and plan adjustments for the next month.

### 3. Global Accessibility & Local-First Privacy
- **9 Languages & 14 Currencies:** Supports French, English, Japanese, Spanish, German, Portuguese, Chinese, Arabic (with RTL layout), and Thai across 14 currencies (EUR, USD, GBP, CHF, CAD, AUD, NZD, JPY, CNY, AED, SAR, MAD, THB, BRL).
- **100% Local-First Storage:** Budgets, expenses, and reflections are stored locally on the device (`localStorage` / WebView storage) with no account required and no behavioral tracking.

### 4. Android App (`MainActivity.kt`) & PWA Support
- **Native Android Wrapper (`io.github.roseline_hm.kakeibo.lite`):** Built with Kotlin, `WebView`, `SwipeRefreshLayout`, edge-to-edge system bars handling, a dedicated offline screen with retry action, external link routing, and native CSV file saving (`CreateDocument` with `text/csv`) & file picker support.
- **PWA Assets:** Includes `manifest.json`, custom Service Worker (`sw.js`), and a privacy policy page (`privacy.html`).

---

## Tech Stack & Architecture

- **Web & PWA:** HTML5, Tailwind CSS, Vanilla JavaScript (ES6+), Web App Manifest (`manifest.json`), Service Worker (`sw.js`), GitHub Pages
- **Android Client:** Kotlin (`MainActivity.kt`), AndroidX `AppCompatActivity`, `WebView` / `WebChromeClient`, `SwipeRefreshLayout`, Material Components, SplashScreen API
- **Privacy & Compliance:** Local-first device storage and dedicated privacy policy (`privacy.html`)

---

## What Is Being Validated During the 14-Day Test
- Smooth daily expense logging and editing on mobile screens
- Offline fallback behavior, pull-to-refresh, and CSV export/import on Android
- Layout and formatting across supported languages and currencies
