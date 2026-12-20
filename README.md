# KopdesAI

A daily AI assistant for Indonesia's village cooperatives: sell subsidised SPHP rice and 3 kg LPG, guard the subsidy rules automatically, close the cash, and draft the daily report — all on one simple phone screen.

Built from a real village cooperative store, Koperasi Desa Merah Putih Taji in Prambanan, Klaten, Indonesia, by its manager, Alfian Prasetyo Utomo (solo Indie entry, Fireworks Ultra-fast Buildathon, Dec 14–20, 2026).

## What it does

- One-tap SPHP/LPG sales with automatic stock movement and a daily target bar
- Subsidy guard: SPHP max 1 pack per buyer per day, LPG max 1 cylinder per buyer per week and 1 per transaction, name normalisation (capitalisation/spacing), next-eligible date shown on rejection
- GAS HABIS board and LPG button lock at zero stock, low-stock warning
- Receipt photo reading via Fireworks Nexus (vision model glm-5p3-flash, OpenAI-compatible endpoint), manual fields as fallback, clearly labelled offline simulation
- Cash closing with automatic match/shortfall calculation, undo last transaction, closing checklist
- Ready-to-copy WhatsApp daily report draft

No villagers' personal data is used: a buyer's nickname is enough for the subsidy guard, and all demo data is sample data.

## Run it

Open `index.html` directly in a phone or desktop browser. No installation, no server.

For live receipt reading, paste your own Fireworks API key into the key field in the page. The key is stored only in that browser and is never part of this repository. Without a key, use the manual fields or the labelled simulation button.

## Built with

- Coding agent: Muse (Meta AI personal agent)
- Fireworks Nexus — vision model glm-5p3-flash for receipt reading
- Plain HTML/CSS/JavaScript, single file
