# 3D Print Cost Calculator — Tunisia

A free, single-file web app to calculate the real cost and selling price of 3D-printed parts, built for Tunisian makers and small print businesses (prices in **TND** by default, with Tunisian VAT and *timbre fiscal* support).

Created and maintained by **Ahmed Yassine Mehrez**.

## Features

- **Modular cost model**: material, machine time (depreciation, maintenance, electricity), labor, overhead, failure risk, hardware, packaging, and unlimited custom costs
- **Editable formulas**: every core module exposes its JavaScript formula, with a per-module reset to defaults
- **Pricing tools**: margin or markup mode, quick presets (25 / 40 / 60 / 80 %), price rounding, VAT (19 / 13 / 7 / 0 %) and stamp duty
- **Target price mode**: enter a desired selling price and see the implied profit, margin and markup
- **Landed cost calculator**: true cost per kg of imported filament (shipping, exchange rate, customs, import VAT, bank fees)
- **Batch pricing**: amortizes setup and design time across a batch
- **Cost breakdown**: donut chart, cost per gram and cost per hour
- **Drag-and-drop** module ordering, enable/disable toggles
- **Multilingual**: Français, English, العربية (with RTL support)
- **Export / import** your configuration as JSON; settings are auto-saved in the browser (`localStorage`)
- **Print / PDF quote** for clients

## Live site

Hosted on GitHub Pages: **https://<your-username>.github.io/<your-repo>/**

## Run locally

No build step and no dependencies. Download or clone the repo and open `index.html` in any modern browser.

```bash
git clone https://github.com/<your-username>/<your-repo>.git
```

## Deployment (GitHub Pages)

1. Push `index.html` and this README to the repository
2. Go to **Settings → Pages**
3. Under **Source**, select the `main` branch and the `/ (root)` folder, then save
4. The site goes live at the URL above after a minute or so

## How the price is calculated

```
Unit cost   = Material + Machine + Labor + Overhead + Hardware + Packaging + Custom + Risk
Price excl. = Cost / (1 − margin)        (margin mode)
            = Cost × (1 + markup)        (markup mode)
Price incl. = Price excl. × (1 + VAT) + Stamp duty / batch size
```

Failure risk is applied as a percentage on top of material, machine, labor, hardware, packaging and custom costs.

## Data and privacy

Everything runs locally in your browser. Nothing is sent to a server. Use **Export** to back up your settings and **Import** to restore them on another device.

## Tech stack

Plain HTML, CSS and vanilla JavaScript in a single `index.html` file.

## Author

**Ahmed Yassine Mehrez**

## License

Add a license of your choice (for example MIT) in a `LICENSE` file.
