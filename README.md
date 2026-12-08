<div align="center">

# Itflix for macOS

**A native, fast, Liquid Glass macOS streaming & cinema hub for movies, TV shows, and anime.**

[![Download Latest Release](https://img.shields.io/badge/Download-Latest%20Release-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/umbedoss/itflix/releases/latest)
[![Platform](https://img.shields.io/badge/macOS-Native%20SwiftUI-1C1C1E?style=for-the-badge&logo=swift&logoColor=white)](https://github.com/umbedoss/itflix/releases/latest)
[![Catalog](https://img.shields.io/badge/Catalog-11%2C000%2B%20Titles-333333?style=for-the-badge)](https://github.com/umbedoss/itflix/releases/tag/database-latest)

[Download Latest Version](https://github.com/umbedoss/itflix/releases/latest) · [Latest Database Snapshot](https://github.com/umbedoss/itflix/releases/tag/database-latest) · [Report a Bug](https://github.com/umbedoss/itflix/issues/new) · [Suggest a Feature](https://github.com/umbedoss/itflix/discussions)

</div>

---

## Overview

**Itflix** brings a complete, distraction-free cinema and series experience to macOS with native SwiftUI Liquid Glass chrome, an offline-first local catalog engine, multi-profile support, and automatic background database syncing. Everything runs locally on your Mac with zero setup — download, open, and start watching.

---

## Features

### Home & Discovery
- **Cinematic Spotlight & Carousels:** High-resolution backdrops, crisp transparent title logos, curated collections, streaming provider hubs, and personalized genre rows.
- **Instant Local Search:** Sub-millisecond search across 11,000+ movies, TV series, anime, collections, directors, and full cast lists.
- **Rich Title Pages (Scheda Film):** Full synopses, trailers, complete cast & crew, chronological sagas/collections, same-kind *More Like This* recommendations, and streaming availability.
- **Smart Language Support:** Seamless **English** and **Italian** localization per profile.

### Playback & Progress
- **Integrated Cinema Player:** Smooth black-curtain transitions, custom macOS Liquid Glass window controls, keyboard shortcuts, and seamless season/episode switching.
- **Reliable Watch Progress:** Saves exact watch position and episode state continuously (on every change, every 5 seconds, and immediately on exit or quit) so **Continue Watching** is always accurate.
- **Next Episode Continuity:** Automatically queues the next episode when you finish watching a series episode.

### Profiles & Personal Cloud Backup
- **100% Local Multi-Profile System:** Independent profiles with custom avatars, language preferences, anime toggle, **Continue Watching**, **My List**, favorites, and ratings.
- **Optional Google Drive Backup (`Itflix-bakup`):** Sign in with Google during onboarding or in Settings to back up and restore your personal profiles, lists, and watch history automatically on app launch and every hour.
- **Offline Showcase:** Graceful offline mode with cached spotlight artwork and instant recovery when your connection returns.

### Automatic Updates & Zero-Setup Architecture
- **Self-Contained macOS Bundle:** Ships with its own embedded Apple Silicon runtime — no Homebrew, Node.js, or external dependencies required.
- **First-Launch Database Bootstrap:** Automatically downloads and installs the latest catalog database from GitHub with live download progress on first run, then keeps it updated in the background.
- **Mandatory App Update Gate:** Automatically checks for new GitHub releases and guides you through updating cleanly without losing your local data.

---

## Installation

1. Go to the [**Latest Release**](https://github.com/umbedoss/itflix/releases/latest) page and download `Itflix-macOS-vX.Y.Z.zip`.
2. Unzip the archive and drag **`ITFLIX.app`** into your **`/Applications`** folder.
3. Launch **Itflix**:
   - *First-launch Gatekeeper note:* Because this app is distributed directly via GitHub Releases, right-click **`ITFLIX.app`** → **Open** the first time (or approve it in **System Settings → Privacy & Security**).
4. On first launch, Itflix automatically downloads the catalog database from [**database-latest**](https://github.com/umbedoss/itflix/releases/tag/database-latest) and opens the onboarding experience.

### Requirements
- **Apple Silicon Mac** (M1 or newer)
- **macOS 26 (Tahoe)** or later

---

## Feedback & Suggestions

- **Found a bug?** Open an issue on [GitHub Issues](https://github.com/umbedoss/itflix/issues/new).
- **Have a feature request?** Start a thread in [GitHub Discussions](https://github.com/umbedoss/itflix/discussions).

---

## Disclaimer & License

Itflix for macOS is an independent personal project developed by **Umberto Dossena** ([@umbedoss](https://github.com/umbedoss)). Metadata and artwork are sourced via TMDB.

All rights reserved.
