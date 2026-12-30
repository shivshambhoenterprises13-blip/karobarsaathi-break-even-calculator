# Break-Even Calculator — KarobarSaathi

A lightweight, fully offline break-even (ब्रेक-ईवन) calculator for Indian small businesses.

## What it does

- Enter **fixed costs** (rent, salaries — per month), **variable cost per unit**, and **selling price per unit**
- Computes: **contribution per unit**, **contribution margin %**, **break-even units** (rounded up to whole units), and **break-even revenue**
- Shows the formula breakdown so users can verify the math
- Handles edge cases: loss-making products, zero fixed costs, price = cost
- Hindi + English labels, Indian ₹ formatting, mobile-first
- Works fully offline — no CDN, fonts, APIs, or tracking

## Usage

### Standalone (no WordPress)

Open `tool/index.html` directly in any modern browser — works from `file://` with zero setup.

### WordPress

1. Copy the `wp-plugin/` folder into `wp-content/plugins/` (or zip it and upload via Plugins → Add New → Upload)
2. Activate **KarobarSaathi Break-Even Calculator**
3. Insert the shortcode anywhere:

```
[ks-break-even-calculator]
```

You can use it multiple times on the same page; each instance works independently.

## Privacy

All calculations run **entirely in the visitor's browser** (plain JavaScript). No data is sent to any server, no cookies are set, no analytics or tracking. Suitable for privacy-conscious audiences and works fully offline.
