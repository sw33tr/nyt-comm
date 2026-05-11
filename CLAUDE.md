# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Static design-asset reference for a Cornell Tech Product Studio project (Fall 2016) built around The New York Times community features. There is no build system, no package manager, and no test suite — all artifacts are hand-authored files.

## Asset overview

| Directory | Contents |
|-----------|----------|
| `sass/` | Single SCSS variables file defining the NYT color palette |
| `fonts/` | Local copies of NYT proprietary typefaces (Cheltenham, Franklin, Graphik, Imperial, Karnak, Stymie, Schnyder, MagSans/Serif/Slab) |
| `svg/` | SVG sprite sheet |
| `email/` | HTML email signature template |
| `sketch/`, `graffle/`, `keynote/` | Binary design files (Sketch, OmniGraffle, Keynote) |
| `img/` | Raster images and banners |

## Key conventions

**Color palette** (`sass/colors.scss`): Variables follow `$color-number` naming where higher numbers are lighter (e.g. `$gray-10` is near-black, `$gray-90` is near-white). The single exception is the blues, where `$blue-50` jumps to a very light tint.

**Font naming**: `{family}-{variant}-{weight}.ttf` — e.g. `cheltenham-cond-normal-700.ttf`. Local files in `fonts/` mirror the CDN at `https://a1.nyt.com/fonts/family/`. `fonts/fonts.md` lists all CDN URLs.

**Email template** (`email/default.html`): Inline-styled HTML only (no external stylesheet). Uses Roboto via Google Fonts for email-client compatibility, not the NYT typefaces.

## What to state before editing

This repo has no linter or formatter. If asked to modify `sass/colors.scss`, confirm the intended color value rather than guessing — NYT brand colors are precise and not interchangeable.
