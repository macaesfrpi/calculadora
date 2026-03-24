# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static single-file web calculator (`calculator.html`) deployed on GitHub Pages at:
`https://macaesfrpi.github.io/calculadora/`

No build step, no dependencies, no package manager — open the file directly in a browser to develop.

## Deploy

Changes go live by pushing to the `main` branch:

```bash
git add calculator.html
git commit -m "message"
git push origin main
```

GitHub Pages builds automatically after each push (takes ~1 minute).

## Architecture

Everything lives in `calculator.html` as a single file with three inline sections:

- **CSS** (`<style>`) — dark theme layout using CSS Grid for the button pad
- **HTML** — static button grid wired via `onclick` attributes
- **JS** (`<script>`) — calculator state managed in plain variables (`current`, `previous`, `operator`, `justCalculated`); keyboard support via `document.addEventListener('keydown')`

There is no framework, module system, or external dependency.
