# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A design and prototype assets archive for a New York Times Community product concept, built at Cornell Tech's Product Studio in Fall 2016. There is no application code, no build system, no tests, and no package manager.

## No Build/Test/Lint Commands

This repo has none. There is no `package.json`, `Makefile`, CI pipeline, or test suite. All artifacts are static design files.

## Git LFS

Three file types are tracked via Git LFS (configured in `.gitattributes`):

- `*.sketch` — Sketch design files
- `*.key` — Keynote presentations
- `*.m4v` — Video prototype

Cloning without LFS installed will produce pointer files instead of the actual assets. Run `git lfs pull` after cloning to fetch them.

## Asset Organization

| Directory | Contents |
|-----------|----------|
| `sketch/` | Wireframes and mockups, organized by sprint (`sprint-1` through `sprint-3`) |
| `graffle/` | OmniGraffle system architecture diagrams |
| `keynote/` | Sprint review and architecture presentation decks |
| `sass/` | SCSS color palette (single file: `colors.scss`) |
| `svg/` | SVG icon sprites |
| `email/` | HTML email template |
| `fonts/` | NYT font family references (Cheltenham, Franklin, Imperial, Karnak, Stymie) |
| `img/` | Screenshots, banners, logos |
| `video/` | m4v prototype demo |

## SCSS Color Conventions

`sass/colors.scss` defines the NYT design token palette. Numeric suffixes indicate lightness: lower number = darker shade (e.g., `$blue-10` is darkest, `$blue-50` is lightest). Semantic aliases (`$text-color`, `$link-color`, `$link-hover-color`) are defined at the bottom of the file.
