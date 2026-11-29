<p align="center">
  <img src="icon.png" alt="Relic" width="88" height="88">
</p>

<h1 align="center">Relic</h1>

<p align="center">
  A fast, zero-backend AI chat client built for older iPads and legacy Safari browsers.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-GPL--3.0-blue.svg" alt="GPL-3.0 License">
  <img src="https://img.shields.io/badge/Dependencies-None-brightgreen.svg" alt="No Dependencies">
  <img src="https://img.shields.io/badge/JS-Pure%20ES5-yellow.svg" alt="Pure ES5">
  <img src="https://img.shields.io/badge/Platform-Legacy%20iOS%20%26%20Web-lightgrey.svg" alt="Legacy iOS Ready">
</p>

---

## Why Relic?

Modern AI web apps quickly break on older hardware like iOS 9–12 iPads because of heavy JS bundles, ES6+ syntax, modern CSS, and `fetch` streaming requirements.

**Relic** runs entirely on **pure ES5 JavaScript**, `-webkit-` Flexbox, and `XMLHttpRequest` streaming. There is no build step, no framework, and no backend server—just static files you can host anywhere and add straight to your iPad Home Screen.

## Features

- **Legacy iPad & Home Screen Ready** — Full Apple Web Clip support (`apple-mobile-web-app-capable`), standalone touch styling, and an on-screen keyboard viewport fix so the top bar stays visible while typing.
- **Live Streaming & Status** — Real-time responses via `XMLHttpRequest` with live status updates (*Connecting*, *Searching the web*, *Thinking*) and a **Stop** button to cancel mid-stream.
- **Free, Keyless Web Search** — Toggle **Web ON/OFF** for any provider. Powered by **Tavily Keyless** with automatic fallback to **Wikipedia** and **DuckDuckGo Instant Answer**—no search API key needed (plus optional Gemini native Google Search with automatic `429` recovery).
- **Quick Model Switcher** — Switch providers, preset models, or Web Search directly from the chat bar without opening menus.
- **All-in-One Settings** — Configure all 8 providers on one screen using curated model presets or custom model IDs.
- **Camera Key Transfer (`kur.html`)** — Open `kur.html` on your phone to encode long API keys into a 2D code, snap a photo on your iPad, and import keys offline inside Relic Settings.
- **Smart Failover** — Automatically switches to another configured provider if you hit HTTP `429` or `5xx` errors.
- **Auto-Detected Bilingual UI** — Supports **English** and **Turkish**, automatically matching your browser language with a manual switch in Settings.
- **100% Local & Private** — API keys, preferences, and chats never leave your device (`localStorage` only).

## Supported Providers

- **Google Gemini** — `gemini-2.5-flash` *(2.5 & 3.x presets + Web Search)*
- **OpenAI** — `gpt-6-luna` *(GPT-6, GPT-5.4 Mini, GPT-4o Mini & custom IDs)*
- **Anthropic Claude** — `claude-sonnet-5` *(direct browser CORS access)*
- **Groq** — `openai/gpt-oss-120b` *(ultra-fast inference)*
- **Mistral** — `mistral-small-latest` *(Mistral & Codestral)*
- **DeepSeek** — `deepseek-flash` *(DeepSeek V4 series)*
- **Cerebras** — `gpt-oss-120b` *(high-speed inference)*
- **OpenRouter** — `openrouter/free` *(unified gateway for free & paid models)*

## Quick Start

1. **Host the files** on GitHub Pages, Cloudflare Pages, or any static HTTPS host.
2. **Add to Home Screen** — Open `index.html` in iPad Safari and tap **Share → Add to Home Screen**.
3. **Add your API keys** — Paste them in **Settings**, or open `kur.html` on your phone to transfer them via camera photo.

> **Tip for iOS Home Screen icons:** Keep `icon.png` in the root folder as an opaque square PNG (`180×180` recommended, without transparency) so iOS displays the logo instead of a page screenshot.

## Files

```text
index.html     Main chat app
kur.html       Phone-to-iPad key transfer tool
icon.png       App & Home Screen icon
logos/         Provider PNG icons (8 files)
LICENSE        GNU GPL v3.0
```

Inside `logos/`: `gemini.png`, `openai.png`, `anthropic.png`, `groq.png`, `mistral.png`, `deepseek.png`, `cerebras.png`, `openrouter.png` *(missing icons automatically fall back to `icon.png`)*.

## Privacy & License

Relic connects directly from your browser to official provider endpoints—no proxy servers, analytics, or tracking. Released under the **GNU General Public License v3.0** (see `LICENSE`).

<p align="center">
  Built by <a href="https://github.com/hasanbkaylan">hasanbkaylan</a>
</p>
