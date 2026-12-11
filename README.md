# ShinobiDex 🍥 — Naruto Character Encyclopedia

**[🌐 Open the live ShinobiDex website](https://shinobidex-naruto.vercel.app)**

**[Original Pokémon Pokédex inspiration](https://github.com/davidmstanleyjr/David-s-Pokemon-Pokedex-App)** · **[Dattebayo API](https://github.com/srivarnav/dattebayo-api)**

A fan-made Naruto character archive with searchable ninja profiles, responsive character cards, and animated 3D card flipping. Built as a standalone HTML/CSS/JavaScript website, requiring no framework or API key.

> **Current limitations:** The character API supplies static images, not genuine front-and-back animated sprites. Clicking a card rotates it to show a ninja dossier and an alternate still image when one is available. The API may be temporarily unavailable or slow. This repository contains a source implementation of the app; the initial Vercel deployment was created separately from an inline source upload.

## Features

- Browse paginated Naruto character records from the Dattebayo API.
- Search characters by name.
- Filter by Hidden Leaf, Sand, Mist, Cloud, Stone, Akatsuki, Uchiha, or Uzumaki.
- Click or tap cards to animate a 180° 3D flip.
- See a character's village/affiliation, clan, rank, and jutsu where the API provides them.
- Use the responsive interface on mobile, tablet, and desktop.
- Loading, empty-state, retry, and missing-image fallbacks.
- Respect reduced-motion preferences.

## Deployment status

The Vercel project is linked to this repository's `main` branch. Commits to `main` are intended to trigger automatic deployments. Verify the most recent deployment in the [Vercel dashboard](https://vercel.com/davidmstanleyjrs-projects/shinobidex-naruto).

## Screenshots

Screenshots have **not yet been captured from a verified rendered browser session**. To avoid misrepresenting mockups as actual app screenshots, no fabricated screenshot images are included. Capture the live desktop and mobile site and save the files as `screenshots/desktop.png` and `screenshots/mobile.png`, then uncomment these Markdown lines:

<!-- ![ShinobiDex desktop screenshot](screenshots/desktop.png) -->
<!-- ![ShinobiDex mobile screenshot](screenshots/mobile.png) -->

## How I built it — step by step

1. **Found the reference repository.** Identified `David-s-Pokemon-Pokedex-App` as the requested Pokédex inspiration and kept it untouched.
2. **Selected the Naruto data source.** Chose the community-maintained Dattebayo API at `https://dattebayo-api.onrender.com`. It exposes paginated Naruto character records, including names, images, and other attributes.
3. **Designed the interface.** Created a dark, Naruto-inspired archive with orange accents, oversized headings, a character grid, search field, village/clan selector, and a reset button.
4. **Built a self-contained front end.** Wrote HTML markup, CSS styles, and JavaScript in `index.html`. This makes the app easy to host on static hosting services without a package manager.
5. **Implemented pagination.** The app requests `GET /characters?page=1&limit=24`, increments the page number, and loads more on demand. The API response's `characters` and `totalCharacters` fields determine what is rendered.
6. **Implemented search.** Typing a character name debounces input and sends a `name` query parameter. New searches reset the current page and card collection.
7. **Implemented filters.** The app matches the selected group against the character's name, clan, and village/affiliation fields. Because filters are applied to fetched records, the app may need to request additional pages to find matches.
8. **Rendered character cards.** The front displays the first available API image, name, and clan. The reverse displays an alternate image if present, plus village, clan, rank, and up to two listed jutsu.
9. **Animated the cards.** CSS uses `perspective`, `transform-style: preserve-3d`, `backface-visibility: hidden`, and `rotateY(180deg)`. JavaScript toggles the `flipped` class when a card is clicked.
10. **Added reliability safeguards.** Image load failures hide broken images. Fetch requests have a timeout; errors show retry feedback. Displayed API text is HTML-escaped before insertion.
11. **Deployed to Vercel.** Created the `shinobidex-naruto` production project and deployed an initial standalone HTML implementation. Vercel reported `READY` and assigned [the production URL](https://shinobidex-naruto.vercel.app).
12. **Published source to GitHub.** Created this separate repository and committed the standalone source and documentation. The GitHub version is a reconstructed source implementation of the deployed design; production synchronization should be verified after linking Git to Vercel.

## Project structure

```text
naruto-shinobidex/
├── index.html         # Complete standalone application
└── README.md          # Project documentation
```

## Run locally

Clone the repository:

```bash
git clone https://github.com/davidmstanleyjr/naruto-shinobidex.git
cd naruto-shinobidex
```

Start a local static server with Python:

```bash
python -m http.server 8000
```

Open **http://localhost:8000** in your browser. Alternatively, open `index.html` directly. The app needs an internet connection for the API, external font files, and character images.

## API details

Base URL: `https://dattebayo-api.onrender.com`

| Request | Purpose |
| --- | --- |
| `GET /characters?page=1&limit=24` | First page of characters |
| `GET /characters?page=2&limit=24` | Next page |
| `GET /characters?name=Naruto&page=1&limit=24` | Search by name |

Example:

```js
const response = await fetch(
  'https://dattebayo-api.onrender.com/characters?page=1&limit=24'
);
if (!response.ok) throw new Error('Unable to load characters');
const { characters, totalCharacters } = await response.json();
```

The API is third-party, and its availability, field completeness, and image licensing are outside this project's control.

## Deploy to Vercel from GitHub

1. Sign in to [Vercel](https://vercel.com).
2. Choose **Add New → Project**.
3. Import the `davidmstanleyjr/naruto-shinobidex` GitHub repository.
4. Select **Other** as the framework preset if prompted; the project is static HTML.
5. Leave the root directory as `./` and use default build settings (no build command required).
6. Click **Deploy**.
7. In the project settings, attach your preferred domain and confirm that the production deployment works.
8. Once Git is connected, subsequent pushes to the production branch should trigger deployments automatically.

**Existing live project:** [shinobidex-naruto.vercel.app](https://shinobidex-naruto.vercel.app). The initial live Vercel project was created before the GitHub repository; do not assume that the existing project automatically deploys this repository until the Git integration is confirmed.

## Known limitations and next steps

- The reverse of a card is a profile view, **not a verified rear-view drawing** of the character.
- Character animation is limited to card motion and hover effects.
- Not every character has complete artwork or metadata.
- Search/filter completeness depends on the external API and its pagination.
- Capture and commit real screenshots after verifying the rendered site.
- Consider a local cached dataset, artwork rights review, and automated browser tests before relying on the project as a production-grade archive.

## Credits

Fan-made educational/portfolio project inspired by the Naruto universe. Character metadata and images are obtained from the [Dattebayo API](https://github.com/srivarnav/dattebayo-api). Naruto and associated characters belong to their respective rights holders; this project is not officially affiliated with them.
