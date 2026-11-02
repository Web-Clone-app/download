<div align="center">

# 🌐 Web Clone — The Next-Gen Anti-Detect & Multi-Session Browser

**Run hundreds of isolated, fingerprint-spoofed browser profiles with zero account bans. The open-source, high-performance alternative to Multilogin, AdsPower, and Dolphin{anty}.**

[![GitHub release](https://img.shields.io/badge/release-v1.0.1-blue.svg?style=for-the-badge&logo=github)](https://github.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey.svg?style=for-the-badge&logo=electron)](https://electronjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6.svg?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org)
[![React](https://img.shields.io/badge/React-18-61DAFB.svg?style=for-the-badge&logo=react)](https://react.dev)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge)](CONTRIBUTING.md)

[Features](#-core-features) • [Why Web Clone?](#-why-web-clone-vs-alternatives) • [Architecture](#-architecture) • [Getting Started](#-getting-started) • [SEO & Use Cases](#-use-cases) • [Roadmap](#-roadmap)

</div>

---

## ⚡ What is Web Clone?

**Web Clone** is a state-of-the-art desktop browser engineered for **multi-accounting, affiliate marketing, digital advertising, web scraping, and identity protection**.

Unlike standard incognito windows or standard browsers that leak your real hardware and IP identity, Web Clone provides **100% physically isolated partition sessions** combined with a **military-grade Fingerprint Stealth Engine**. Every tab and profile mimics an authentic, unique consumer device with randomized canvas signatures, WebGL vendor parameters, audio noise, screen resolutions, and font sets.

---

## 🔥 Key Highlights

- 🛡️ **True Hardware Fingerprint Spoofing**: Canvas, WebGL, AudioContext, Font enumeration, ClientRects, WebRTC, and Battery API.
- 📂 **Multi-Session Partition Isolation**: Zero cookie or local storage leakage between profiles. Nested profiles allow multi-level hierarchy.
- 🌐 **Per-Profile Proxy Routing**: Dedicated HTTP, HTTPS, and SOCKS5 proxy binding for each profile with auto-geo matching.
- ⚡ **Lightweight & High Performance**: Built with Electron Vite and React 18 with virtualized tree rendering and automated memory freezing for inactive tabs.
- 🕒 **Safety Net Undo-Delete System**: 10-second countdown recovery prevents accidental deletion of mission-critical profiles and workspaces.
- 🌍 **Internationalization (i18n)**: Native English and Vietnamese support with auto-locale detection.
- 🔄 **Automated Silent Updates**: Integrated GitHub Release auto-updater keeping your fingerprint engines constantly up-to-date against latest anti-bot definitions.

---

## 🚀 Core Features

### 1. 🎭 Deep Stealth Anti-Detect Engine
Bypasses sophisticated anti-bot systems including **Cloudflare Turnstile, PerimeterX, DataDome, Akamai, and Kasada**.
- **Dynamic Hardware Concurrency & RAM**: Mock realistic CPU cores (`4, 6, 8, 12, 16`) and device memory (`4GB, 8GB, 16GB, 32GB`).
- **WebGL Vendor & Renderer Spoofing**: Emulates NVIDIA GeForce RTX, AMD Radeon, and Apple Silicon M-series GPUs.
- **Canvas & AudioContext Noise Injection**: Introduces subtle mathematical micro-deviations to prevent hash-based tracking without rendering distortions.
- **Font Fingerprint Masking**: Spoofs `document.fonts` and canvas text width measurements across Windows, macOS, and Linux profiles.
- **WebRTC Shield**: Blocks private IP leakage while supporting custom public relay IPs.

### 2. 🗂️ Infinite Isolated Profiles & Nested Tree Hierarchy
- Run 10, 50, or 500+ independent browsing contexts without mutual interference.
- **Nested Profiles**: Organize profiles inside parent folders/workspaces with inherited or isolated proxy configurations.
- **Cookie & Storage Management**: Inspect, edit, export, and import Netscape/JSON cookies with one click.

### 3. 🛡️ Native Desktop Experience & Productive Workflow
- **Chrome-Like Native Context Menu**: Inspect elements, open links in new isolated tabs, reload, copy clean URLs, and print.
- **Quick Search & Filter**: Instantly find any profile, account, or website across complex workspace hierarchies.
- **Dark / Light Glassmorphism UI**: Beautiful UI built with Tailwind CSS and Lucide icons following modern UX standards.

---

## 📊 Why Web Clone vs. Alternatives?

| Feature | Regular Chrome / Incognito | Commercial Tools (Multilogin, AdsPower) | **Web Clone (Open Source)** |
| :--- | :---: | :---: | :---: |
| **Price** | Free | $50 - $300+ / month | **100% Free & Open Source** |
| **Data Privacy** | Tracks everything | Stored on 3rd-party servers | **100% Local / Self-Hosted** |
| **Fingerprint Spoofing** | ❌ None | ✅ Yes | ✅ **Full Engine (Canvas, WebGL, Fonts)** |
| **Partition Isolation** | ❌ Shared session | ✅ Yes | ✅ **Strict Partition Isolation** |
| **Nested Profiles** | ❌ No | ⚠️ Rare / Complex | ✅ **Native Folder & Profile Tree** |
| **Undo Protection** | ❌ No | ❌ Instant delete | ✅ **10s Grace Period Undo Toast** |
| **Custom Code & Modding** | ❌ Closed | ❌ Closed Source | ✅ **TypeScript & Electron Extensible** |

---

## 🎯 Use Cases

- **Affiliate & Performance Marketing**: Run multiple Facebook Ads, Google Ads, TikTok Ads, and Bing Ads accounts without triggering automated security suspensions.
- **E-Commerce Operations**: Manage multiple seller storefronts on Amazon, eBay, Etsy, Walmart, and Shopee from a single machine.
- **Social Media Management**: Effortlessly operate hundreds of Instagram, Twitter/X, Reddit, Discord, and Telegram profiles.
- **Web Scraping & Data Mining**: Collect public market intelligence and price comparisons without encountering rate limits or CAPTCHA loops.
- **Crypto & Web3 Operations**: Safely manage isolated wallet extensions, testnets, and airdrop campaigns across isolated browser instances.
- **QA & Web Development**: Test localized experiences, multi-tenant authentication, and cross-browser environments on demand.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                       Web Clone Core                        │
└──────────────────────────────┬──────────────────────────────┘
                               │
       ┌───────────────────────┴───────────────────────┐
       ▼                                               ▼
┌───────────────────────────────┐     ┌───────────────────────────────┐
│       Electron Main Process   │     │    React 18 Renderer (UI)     │
│ ───────────────────────────── │     │ ───────────────────────────── │
│ • Profile & Storage Service   │◄───►│ • Virtualized Profile Tree    │
│ • Proxy & Network Controller  │ IPC │ • Fast Tab Management         │
│ • Update & Security Manager   │     │ • Cookie & Proxy Modals       │
└──────────────┬────────────────┘     └───────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────┐
│            Isolated Webview Partitions (Chromium)           │
│  [Profile 1: persist:p1]  [Profile 2: persist:p2]  [...]    │
│  ┌─────────────────────┐  ┌─────────────────────┐           │
│  │ Preload Stealth Hook│  │ Preload Stealth Hook│           │
│  │ • Canvas / WebGL    │  │ • Audio / Hardware  │           │
│  │ • Font spoofing     │  │ • WebRTC leak guard │           │
│  └─────────────────────┘  └─────────────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

---

## 🗺️ Roadmap

- [x] Multi-session partition isolation
- [x] Dynamic Canvas & WebGL fingerprint spoofing
- [x] AudioContext & Font fingerprint injection
- [x] Nested profiles & quick search
- [x] Multi-language support (English / Vietnamese)
- [x] Undo-delete countdown safety mechanism
- [ ] Built-in residential proxy checker & latency tester
- [ ] Chrome extension store sync per partition
- [ ] Cloud backup & end-to-end encrypted profile sharing

---
