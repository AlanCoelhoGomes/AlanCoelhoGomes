# L&S Locadora — Offline-First Billing & Field Collection System

> Source code is private (it holds a real family business's customer data). This page describes the problem, the architecture and the decisions behind it.

## The problem

A family business in Petrolina, Brazil rents coin-operated snooker tables to bars across **26 towns** in the countryside. Every month a collector drives the route, reads each table's mechanical counter, splits the takings with the bar owner and writes everything on paper. The office kept the records in a **Microsoft Access 2010** database.

Three constraints shaped everything:

1. **No internet on most of the route.** Many bars are in rural areas without mobile coverage.
2. **The main user is non-technical and has reading difficulties.** The system had to be easier than paper, or it wouldn't be used.
3. **Zero budget for infrastructure.** Free tiers only.

## What I built

- **Data migration:** imported ~590 clients and their tables from the Access database into PostgreSQL (Supabase) with a Python migration script.
- **Web system (Next.js + TypeScript):** billing by town ("folders" like the paper ones), digital billing slips that mirror the paper layout, debt and credit tracking, table ownership transfers, QR-code generation for table labels, an admin dashboard and 58 mm thermal-printer receipts. Installable as a PWA on a tablet.
- **Offline-first Android app (React Native / Expo):** "Prepare for the field" downloads every town and table to local SQLite. The collector works the whole route in airplane mode; pending slips sync automatically when a connection returns. A diagnostics screen shows what is still waiting to sync.
- **Automatic GPS:** each table's location is captured when a slip is saved (with a 5-second timeout so it never blocks offline work), so the address becomes a tappable map link next time.
- **Accessibility-first UI:** minimum 26 px text everywhere, Atkinson Hyperlegible font (designed for low-vision readers), one action per screen, big buttons.

## Architecture

```mermaid
flowchart LR
    A[Collector's tablet<br/>React Native app] -- offline --> B[(SQLite<br/>local cache + pending slips)]
    B -- sync when online --> C[(Supabase<br/>PostgreSQL)]
    D[Office / admin<br/>Next.js web app on Vercel] <--> C
    E[QR labels on tables] -- scan --> A
```

## Decisions worth mentioning

| Decision | Why |
|---|---|
| Moved offline support from the web app to a native app | Several attempts with IndexedDB in the browser were unreliable; SQLite on the device made offline work predictable |
| Slip layout copies the paper form | The user already knows the paper; nothing new to learn |
| Sync writes the billing record, updates the table's counter reading and marks the town's monthly route | So the web dashboard instantly shows which tables were collected |
| GPS stored only if the table has no coordinates yet | Prevents test runs or a bad fix overwriting a good location |

## Status

Field-tested end to end (offline route → sync → dashboard). Adoption by the business is pending — the owner is used to paper, so the next step is a gradual rollout.

## Related prototype

**Token counter (ESP32):** a low-power device for each table that counts plays, stores the count in flash and shows an HMAC-signed QR code on an e-ink screen. The bar owner scans it with their own phone, which removes the monthly trip entirely — no SIM card or Wi-Fi needed. Simulated end to end in Wokwi.

**Stack:** TypeScript · Next.js · React · React Native / Expo · Supabase (PostgreSQL) · SQLite · Python · ESP32 / C++
