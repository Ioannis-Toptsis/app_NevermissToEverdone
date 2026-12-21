<div align="center">

# 🌙 Nevermiss to Everdone

**An unofficial companion dashboard for *Neverness to Everness***

![Status](https://img.shields.io/badge/status-no%20longer%20maintained-lightgrey)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

[🇬🇧 English](#english) · [🇩🇪 Deutsch](#deutsch)

</div>

---

<a id="english"></a>

## 🇬🇧 English

### Overview

Nevermiss to Everdone keeps track of your dailies, weeklies and checklists in *Neverness to Everness*. It shows when the next server reset happens and lets you tick off tasks, either as a guest in your browser or with an account that syncs across devices.

### Features

- 📅 **Dailies & weeklies** tracker with checklists per section
- ⏰ **Reset timers** for daily and weekly resets in your chosen time zone
- 📝 **Personal todo list** that never resets
- 👤 **Guest mode**: start right away, progress is stored in the browser
- ☁️ **Accounts** with email/password or Google sign-in to sync progress
- 🔗 **Quick links** to map, wiki and build guides
- 🌍 **English and German** interface, responsive on desktop and mobile

### Tech stack

| Area | Technology |
| --- | --- |
| Framework | Next.js 15 (App Router), React 19, TypeScript |
| UI | Tailwind CSS 3, lucide-react, dnd-kit |
| Data | SQLite via `node:sqlite` (file `data/app.db`) |
| Auth | bcryptjs, httpOnly session cookies, Google OAuth, zod |
| Time | date-fns, date-fns-tz |

### Getting started

Requires **Node.js 22.5 or newer** (built-in `node:sqlite`).

```bash
git clone https://github.com/Ioannis-Toptsis/app_NevermissToEverdone.git
cd app_NevermissToEverdone
npm install
cp .env.example .env.local
npm run dev                 # http://localhost:4000
```

Production: `npm run build` and `npm start` (also port 4000).

### Configuration

| Variable | Purpose |
| --- | --- |
| `APP_URL` | Public URL, used for the Google OAuth callback |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in (optional) |
| `NEXT_PUBLIC_MAP_URL`, `NEXT_PUBLIC_WIKI_URL`, `NEXT_PUBLIC_BUILD_GUIDE_URL` | Quick links |
| `NEXT_PUBLIC_BACKGROUND_VIDEO_URL` | Optional background video |

### Project structure

```text
src/app/          Pages, API routes (login, register, logout, Google OAuth, user state), legal pages
src/components/   Dashboard, background video, SEO sections
src/lib/          Task data, translations, reset logic, SEO
src/lib/server/   SQLite database, sessions, Google OAuth
```

### Status & license

No longer actively developed and will not receive further updates. This is an unofficial fan project and is not affiliated with the game's publisher. Released under the [MIT License](LICENSE).

---

<a id="deutsch"></a>

## 🇩🇪 Deutsch

### Überblick

Nevermiss to Everdone behält deine Dailys, Weeklys und Checklisten in *Neverness to Everness* im Blick. Es zeigt, wann der nächste Server-Reset ist, und du hakst Aufgaben ab: als Gast im Browser oder mit einem Konto, das zwischen deinen Geräten synchronisiert.

### Funktionen

- 📅 **Dailys & Weeklys** mit Checklisten pro Bereich
- ⏰ **Reset-Timer** für tägliche und wöchentliche Resets in deiner Zeitzone
- 📝 **Eigene Todo-Liste**, die nie zurückgesetzt wird
- 👤 **Gastmodus**: sofort loslegen, der Fortschritt bleibt im Browser
- ☁️ **Konten** mit E-Mail/Passwort oder Google-Login zum Synchronisieren
- 🔗 **Schnellzugriff** auf Karte, Wiki und Build-Guides
- 🌍 Oberfläche auf **Englisch und Deutsch**, passt sich Desktop und Handy an

### Technik

| Bereich | Technik |
| --- | --- |
| Framework | Next.js 15 (App Router), React 19, TypeScript |
| Oberfläche | Tailwind CSS 3, lucide-react, dnd-kit |
| Daten | SQLite über `node:sqlite` (Datei `data/app.db`) |
| Anmeldung | bcryptjs, httpOnly-Session-Cookies, Google OAuth, zod |
| Zeit | date-fns, date-fns-tz |

### Schnellstart

Voraussetzung: **Node.js 22.5 oder neuer** (eingebautes `node:sqlite`).

```bash
git clone https://github.com/Ioannis-Toptsis/app_NevermissToEverdone.git
cd app_NevermissToEverdone
npm install
cp .env.example .env.local
npm run dev                 # http://localhost:4000
```

Produktion: `npm run build` und `npm start` (ebenfalls Port 4000).

### Konfiguration

| Variable | Zweck |
| --- | --- |
| `APP_URL` | Öffentliche URL, wird für den Google-Login gebraucht |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google-Login (optional) |
| `NEXT_PUBLIC_MAP_URL`, `NEXT_PUBLIC_WIKI_URL`, `NEXT_PUBLIC_BUILD_GUIDE_URL` | Schnellzugriff-Links |
| `NEXT_PUBLIC_BACKGROUND_VIDEO_URL` | Optionales Hintergrundvideo |

### Projektstruktur

```text
src/app/          Seiten, API-Routen (Login, Registrierung, Logout, Google-Login, Fortschritt), Rechtliches
src/components/   Dashboard, Hintergrundvideo, SEO-Bereiche
src/lib/          Aufgaben-Daten, Übersetzungen, Reset-Logik, SEO
src/lib/server/   SQLite-Datenbank, Sessions, Google-Login
```

### Status & Lizenz

Wird nicht mehr aktiv weiterentwickelt und bekommt keine Updates mehr. Inoffizielles Fan-Projekt, nicht mit dem Publisher des Spiels verbunden. Veröffentlicht unter der [MIT-Lizenz](LICENSE).

---

<div align="center">
<sub>Made with ❤️ by <b>Ioannis Toptsis (Janni)</b> · <a href="https://janni.fun">janni.fun</a> · <a href="https://janni.fun/discord">Discord</a></sub>
</div>
