# Winter Carnival Fundraising Thermometer Tracker

A self-contained, single-file web application for running **Winter Carnival fundraising thermometers** with support for **multiple simultaneous trackers**, **Paid vs. Will Pay Soon pledge tracking**, a **private back-end ledger**, **full-screen projector stage modes** (hiding donor names and logs), **four switchable themes**, **SVG winter sprite motifs**, and **Google Forms / Google Apps Script / CSV / JSON** workflows.

---

## Features

### Multi-Tracker & Pledge Management
- **Multiple Simultaneous Trackers**: Create, select, edit, and manage multiple independent fundraising trackers at once (for example, Ice Sculpture Raffle, Polar Plunge, or Hot Cocoa & Skate Rentals).
- **Custom Goals, Currency & Milestones**: Configure target amounts, currency symbols, and percentage milestones per tracker.
- **Paid vs. Will Pay Soon**: Log contributions as **Paid** or **Will Pay Soon**, toggle pledge statuses with one click in the back-end log, and choose whether thermometers display **Paid + Pledges** or **Paid Only**.
- **Private Back-End Ledger**: Keep donor names, statuses, notes, and timestamps in the back-end log and quick-entry panel while keeping public-facing boards and projector screens free of donor names and raw log rows.

### Full-Screen Projector & Board Views
- **Project Active (`F`)**: Full-screen thermometer view for the currently selected tracker with zero donor names or ledger tables.
- **Project Grid**: Full-screen multi-tracker view displaying all active trackers side by side.
- **Board / Grid & Dynamic Scaling**: View multiple trackers simultaneously with layout density options (**Auto Adapt**, **Detailed**, **Compact**) and optional pledge breakdown indicators.
- **Keyboard Shortcuts**: Press `F` to toggle full-screen stage projection and `Escape` to exit stage mode.

### Themes & Winter Sprite Motifs
- **Four Switchable Themes** (persisted in `localStorage`):
  - **Nordic Ledger**
  - **Classic Carnival**
  - **Aurora Borealis**
  - **Frost & Pine**
- **SVG Winter Sprites**: Customize winter motifs (such as snowflakes, pine boughs, ribbons, skates, and lanterns), motif set (**Winter Motifs Mix**, **Snowflakes Only**, **Minimal**, **Hidden**), density (**Sparse**, **Balanced**, **Rich**), and drift animation (respecting reduced-motion preferences).

### Data Persistence & Google Forms / Sheet Integration
- **Automatic Local Persistence**: Saves trackers, entries, theme selections, and sprite preferences automatically in browser `localStorage`.
- **CSV & JSON Import/Export**: Export entries or full app state as CSV/JSON and import data for backup or spreadsheet workflows.
- **Google Forms / Google Apps Script Guide**: Includes a built-in reference/helper modal explaining how to connect a Google Form + Google Sheets / Apps Script webhook or CSV export to update tracker totals.

---

## Getting Started

1. Download or clone the repository containing `index.html`.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari). No build step, server, or external database is required for local use.

---

## Connecting Google Forms & Google Sheets

Because `index.html` runs client-side in the browser:
1. Create a **Google Form** with fields such as *Tracker Name*, *Donor Name*, *Amount*, and *Status* (`Paid` or `Will Pay Soon`), linked to a **Google Sheet**.
2. Use the built-in **Google Form / Sync** modal in the app for setup steps, a sample Google Apps Script pattern, and CSV/JSON import/export instructions.
3. Export responses as CSV/JSON or sync via your configured endpoint/script to update tracker figures.

---

## Project Structure

```text
.
├── index.html   # Complete self-contained application (HTML, styles, SVG sprites, and client-side logic)
└── README.md    # Repository documentation