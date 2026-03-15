# Catering Quote Builder

A single-file HTML tool for catering managers to build, price, and export event quotes — fast. No server, no framework, no install.

## What It Does

- **Event info header** — client name, event date, venue, guest count, event type
- **Menu builder** — add food, beverage, and package line items with per-person pricing and quantities; subtotals calculate automatically
- **Service fees** — staffing (hours × rate) for staff + captain/supervisor, linen/equipment rentals, setup/breakdown, kitchen/chef, delivery
- **Gratuity toggle** — enable and set % gratuity on the full pre-tax amount
- **Quote summary** — menu subtotal, fees, gratuity, tax, grand total, per-person cost
- **Minimum guarantee** — set a floor and the tool flags if the quote falls below it
- **Notes field** — dietary restrictions, timeline, special instructions
- **Print/PDF export** — clean print CSS hides all UI chrome; prints as a client-ready document
- **Copy to clipboard** — one click to grab the grand total
- **Auto-save** — everything persists in `localStorage`; reopening the browser restores the quote

## Demo Preloaded

Opens with a sample quote: **Riverside Wedding — Smith & Johnson, 120 guests, 3-course dinner** with full menu, staffing, gratuity, and minimum guarantee enabled. Replace with your own event to start a new quote.

## How to Open

Just open the file in any browser:

```bash
open ~/Documents/Ai\ projects/Personal/catering-quote/index.html
```

Or double-click `index.html` in Finder. No server, no build step, no internet required.

## How to Print / Export PDF

Click **⎙ Print / Export PDF** in the top bar, then choose "Save as PDF" in the print dialog. The UI chrome (buttons, nav, toggles) disappears and only the quote content prints.

## What to Change / Add Next

**Quick wins:**
- Add your company logo to the print header via a `<img>` tag in the print-only section
- Swap the default tax rate (currently 8.25%) to your local rate
- Add a signature line / acceptance block for the print view

**Short-term features:**
- Multiple saved quotes (currently only one active quote in localStorage)
- Line item notes/descriptions per menu item
- Per-item tax categorization (food vs. service fees often taxed differently)
- Quote versioning / revision tracking

**Bigger ideas:**
- Export to PDF via Puppeteer or a serverless function
- Email the quote directly from the tool
- Quote comparison mode (show multiple options side-by-side)
- CRM integration — pull client info from a contact database
- Template library — save common menu packages as reusable templates

## Stack

Single HTML file. Vanilla JS. No CDN dependencies. No build step. Works offline.
