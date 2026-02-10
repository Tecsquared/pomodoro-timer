# CLAUDE.md - Pomodoro Timer Widget

## Project Overview

**Pomodoro Timer** is an embeddable widget designed for the "LL: Language Learning Hub" Notion template by Language Layouts. It features a surrealist clock character illustration with animated clock hands counting down work/break sessions.

## Tech Stack

- **Single file:** `index.html` containing all HTML, CSS, and JavaScript
- **No frameworks, no build tools** — plain vanilla web technologies only
- **Image embedded as base64** — fully self-contained, zero external dependencies (except Google Fonts)
- **Hosted on GitHub Pages** — embedded in Notion via `/embed` block

## Design Guidelines

- **Style:** Surrealist minimalist — matches the Language Layouts illustration aesthetic
- **Color palette:** Orange (#F28C38) for work, teal (#4A9B8E) for short break, blue (#3A7BD5) for long break
- **Typography:** Bebas Neue (headings/time), Inter (body) — matching Language Layouts brand
- **Target:** Notion embed iframe — must work at various sizes

## Conventions

- All code lives in one `index.html` file (inline `<style>` and `<script>` tags)
- Write well-commented code with section markers (`<!-- ===== SECTION ===== -->`)
- Favor readability over cleverness
- CSS variables for all colors and key dimensions
- JavaScript organized in clearly labeled sections
- localStorage wrapped in try/catch (may be blocked in iframe context)
- `?debug` URL parameter enables rapid testing with shortened durations
