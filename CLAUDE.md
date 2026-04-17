# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Alchemi is a static landing page for a digital agency. The entire codebase is a single `index.html` file with embedded CSS — no build system, no dependencies, no JavaScript framework.

## Development

Open directly in a browser or serve locally:

```bash
open index.html
# or
python3 -m http.server
```

## Architecture

Everything lives in `index.html`:

- **CSS (~300 lines)**: Design tokens via CSS custom properties (dark theme, purple accents), responsive grid layout with breakpoints at 768px and 500px, Inter font from Google Fonts.
- **HTML (~170 lines)**: Fixed nav → hero → 6-card services grid → contact form → footer.

The contact form has no backend — form submissions are not wired up to any service.
