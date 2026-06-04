# BATAS Report Generator

A lightweight mobile-first web app for BATAS teachers to write warm, AI-generated daily classroom reports for parents.

**Live:** `https://batas-reports.vercel.app` *(replace with your URL once deployed)*

## Features

- 📅 Auto date in English format
- 👧 Real student roster (loaded from school records)
- 🎨 Program filter — Quran Learning Club, Adab, STEAM, Pelita
- 😊 Tap-smiley mood selector
- 📸 Two classroom photo uploads (browser-side)
- ✨ AI-generated parent narrative (powered by Claude Haiku)
- 📄 One-tap export to printable A4 PDF
- 📱 PWA — installs to the home screen on iOS and Android

## Stack

- Plain HTML + React (via Babel in-browser, no build step)
- Anthropic Claude (Haiku) for AI generation, via a Vercel serverless function
- No database in this minimal version — for multi-teacher accounts and report history, see the `deploy/` package with Supabase

## Deploy

See [`PUSH-TO-GITHUB.md`](./PUSH-TO-GITHUB.md) for the 8-minute setup.

## Cost

~$0.001 per generated report (Claude Haiku) + Vercel free tier hosting = effectively free for a small school.

## License

Private — internal use at BATAS only.
