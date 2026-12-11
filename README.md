# Idle Quest RPG

A self-contained, mobile-friendly idle fantasy RPG that runs as a static website. No build step, package installation, backend, or external assets are required.

## Play locally

Open `index.html` in a modern browser.

## Features

- Automatic real-time idle combat with manual attacks and abilities.
- Four unlockable adventure regions with scaling enemies.
- Hero levels, XP, health, mana, attack, defense, critical hits, and power.
- Power Strike, optional Whirlwind, and Meditation skills.
- Equipment slots, item rarities, merchant, potions, and gems.
- Training upgrades, quests, loot drops, and offline progress.
- Automatic local saves, manual save, JSON export, and reset.
- Responsive layout for desktop and mobile.

## GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Wait for the Pages deployment to finish. The game will be available at the repository's GitHub Pages URL.

The game stores progress in the browser's local storage. Saves are device/browser-specific. Use **Export save** to back up progress.

## Project structure

- `index.html` — complete game, styles, and gameplay logic.
- `README.md` — setup and deployment instructions.
- `.nojekyll` — disables Jekyll processing for static hosting.

## License

All rights reserved. See repository owner for permission to reuse or redistribute.
