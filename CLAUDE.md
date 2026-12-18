# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Jekyll-based static website for "Elternforum Oberrüti" (Parent Forum Oberrüti), a parent association in Switzerland that organizes events and activities for families and children. The site is hosted on GitHub Pages and uses a custom design with minimal theme customization.

## Development Commands

### Starting the Development Server
```bash
bundle exec jekyll serve
```
This starts the Jekyll development server with live reload. The site will be available at `http://localhost:4000`.

**Important**: Changes to `_config.yml` require a server restart to take effect.

### Installing Dependencies
```bash
bundle install
```
Installs Ruby gems specified in the Gemfile.

## Architecture & Structure

### Content Management

**Events System**:
- Events are stored in `_data/events.yml` organized by year (y2023 … y2026); the homepage loops over all years
- Each event entry contains: title, from/to dates, cover image, short description, and link
- Events are rendered on the homepage (`index.html`) using the `events` layout
- Client-side JavaScript filters out past events (unless `?all` parameter is present)
- Event detail pages live in the `_events/` collection directory

**Jekyll Collections**:
- `_events/` - Contains markdown files for individual event pages (configured in `_config.yml`)
- Output: true, Permalink: `/events/:path`

### Layouts & Templates

**Layouts** (`_layouts/`):
- `default.html` - Base layout with navigation and main content area
- `events.html` - Extends default without the page title block (used by the homepage)

**Includes** (`_includes/`):
- `navigation.html` - Site header with logo and navigation (mobile menu toggle)
- `footer.html` - Site footer
- `season.html` - Season stylesheet and particles

**Data Files** (`_data/`):
- `events.yml` - Event entries organized by year
- Homepage cards and projects overview show mini flyers: first page of the event's `flyer_pdf:` rendered to `assets/img/flyer-mini/<same name>.webp` (e.g. `pdftoppm -f 1 -l 1 -scale-to-x 700 -scale-to-y -1 -png`, then WebP). Events without `flyer_pdf:` get a flyer-style placeholder («Flyer folgt»). `flyer_farbe:` sets the event's accent color (from its flyer)
- Event pages set `cover:` (photo without date), shown at the top of the event page
- `navigation.yml` - Navigation menu items (Home, Projekte, Verein, Mitglied werden; `cta: true` = highlighted button)
- `altersgruppen.yml` - "Für jedes Alter" cards on the homepage

### Assets

**CSS** (`assets/css/`):
- `site.css` - Complete base design (header, homepage, cards, subpages, footer); colors as CSS variables in `:root`
- `flyer-stil.css` - Loaded after site.css and the season CSS: flyer look (cream paper, Fraunces + Lato, muted accent colors, mini-flyer cards); overrides site.css
- `winter.css`, `spring.css`, `herbst.css` - Season themes: particles plus `--season-*` color variables (selected via `season:` in `_config.yml`)

**Fonts** (`assets/fonts/`): Fraunces (headings) and Lato (text) like the flyers, self-hosted (no Google Fonts request); Plus Jakarta Sans is the old site.css fallback

**Logo**: `assets/img/logo-flyer.webp` (script logo taken from the flyer PDFs)

**Images** (`assets/img/`):
- Event cover images, flyers, and photos
- Referenced in events.yml and markdown content

### Key Pages

- `index.html` - Homepage with welcome message and upcoming events list
- `about.md` - Association information
- `projects.md` - Projects overview
- `join.md` - Membership information
- `404.html` - Error page

### SEO

- `_includes/seo.html` renders title, description, canonical, Open Graph and JSON-LD (Organization on the homepage, Event on event pages for upcoming dates from events.yml; only rendered at build time, so rebuild after adding events)
- `url` in `_config.yml` must stay set (sitemap, canonical, og:image); `ort:` holds PLZ/Gemeinde/Kanton
- Plugins: jekyll-sitemap, jekyll-redirect-from (old URLs via `redirect_from:`); own `robots.txt` (Cloudflare prepends its managed content signals)
- Internal links without `.html` (pages use `permalink: /about` etc.)

### Site Configuration

**`_config.yml`**:
- Title: "Elternforum Oberrüti"
- Email: info@elternforum-oberrueti.ch
- GitHub username: ef-oberrueti
- Collections configuration for events
- No baseurl (hosted at root domain)

## Working with Events

### Adding a New Event

1. Add an entry to `_data/events.yml` under the appropriate year section:
```yaml
- title: Event Name
  from: YYYY-MM-DD
  to: YYYY-MM-DD  # optional, omit for single-day events
  cover: image-filename.jpg
  short: Brief description
  link: events/event-slug.html
  provisorisch: true  # optional: date not fixed yet (stamp on the photo + note on the homepage, left out of JSON-LD); delete the line once confirmed
```

2. Create a markdown file in `_events/` with the event details:
```yaml
---
layout: default
title: Event Name
short: Brief description
cover: photo.webp  # photo without date
flyer_pdf: Flyer_Event_2027.pdf  # download button; also render assets/img/flyer-mini/Flyer_Event_2027.webp
flyer_farbe: "#386f62"  # accent color from the flyer
seo_title: "Event Oberrüti – what it is"  # Google/browser title, include "Oberrüti"
description: SEO description (Swiss spelling: ss, not ß)
location: Doppelturnhalle Oberrüti  # needed for Google event data (schema.org Event)
og_image: og/photo.jpg  # 1200x630 JPG in assets/img/og/ for WhatsApp previews
cover_alt: What the photo shows
---
[Event content in markdown]
```

3. Add event images to `assets/img/`

### Date Filtering Logic

The homepage uses JavaScript to hide past events by comparing the `data-event-to` (or `data-event-from`) attribute with today's date. Events are removed from the DOM if they've passed. Use `?all` query parameter to view all events.

## Styling Conventions

- Custom CSS properties for theming (e.g., `--accent-color`, `--bullet`)
- Responsive design with viewport meta tag
- Center-aligned homepage content
- Event items use data attributes for date-based filtering

## Important Notes

- The site uses Jekyll 4.4.1 and the minima theme (v2.5) as a base
- Content is in German (Switzerland)
- WhatsApp group integration for community communication
- Images should be optimized before adding (see existing "-low" suffixed images)
- The `vendor/bundle/` directory contains Ruby gems and should not be modified
