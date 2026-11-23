# BookCollector

**Your books, on a shelf in your pocket.** Find a book by title, author or ISBN, or scan its barcode. Track what you want to read, what you're reading and what you've finished. Everything stays on your device.

Built with [Expo](https://expo.dev) and Expo Router for iOS, Android and web.

<p align="center">
  <img src="docs/screenshots/shelf.png" width="230" alt="Collection shown as book spines on a wooden shelf" />
  <img src="docs/screenshots/book.png" width="230" alt="Book detail with Owned toggle, reading status, rating and note" />
  <img src="docs/screenshots/search.png" width="230" alt="Search results with covers and Add buttons" />
</p>

## What it does

### A bookcase, not a spreadsheet
Your Collection opens as a wooden bookcase with one shelf per reading status: **Want to read**, **Reading**, **Read**. Tap a spine to pull it halfway out, and tap it again to open the book. If you'd rather see covers or a plain list, switch with one tap. The app remembers your choice.

Filter by status and sort by recently added, title, author or rating.

### Find or scan
Search the Google Books catalog by title, author or ISBN. In a bookshop, scan the barcode instead. If you already own that ISBN, the book page says so before you buy a second copy.

### Make each book yours
Each Book has a reading status, an optional 1–5 star rating, a free-text note, and an **Owned** flag. The Owned flag is separate from the reading status, so a book can be on your list before it's on your shelf.

### Stats
See how many books you have, how many you've added each month, how your ratings are spread, and your top authors.

<p align="center">
  <img src="docs/screenshots/stats.png" width="230" alt="Stats: total, books added per month, ratings, top authors" />
</p>

### Private by default
There's no account and no server. Your Collection lives in SQLite on the device. The only network call is the catalog search.

See [GLOSSARY.md](GLOSSARY.md) for the domain terms.

## Setup

1. Install dependencies

   ```bash
   npm install
   ```

2. Add a Google Books API key. Create one in the [Google Cloud Console](https://console.cloud.google.com/) (enable the Books API and restrict the key to it), then put it in `.env.local` in the project root:

   ```
   EXPO_PUBLIC_GOOGLE_BOOKS_KEY=your_key_here
   ```

   `.env*.local` is git-ignored. `EXPO_PUBLIC_*` variables are bundled into the app, so never reuse this key for anything else.

3. Start the app

   ```bash
   npx expo start
   ```

   Restart with `-c` after changing env vars. Barcode scanning needs a real device with a camera.

## Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Start the dev server |
| `npm run ios` / `npm run android` / `npm run web` | Start on a platform |
| `npm test` | Run unit tests (Jest) |
| `npm run lint` | Lint |
| `npx tsc --noEmit` | Typecheck |

## Structure

- `src/app/`: screens (Expo Router). `(tabs)` holds Collection, Search and Stats, and `book/[volumeId]` holds the detail view.
- `src/components/`: shared UI (shelf, book row, collection bar, scan sheet).
- `src/lib/`: collection model and storage (in-memory and SQLite), Google Books search and parsing, ISBN handling, shelf layout, stats, strings, theme.

## Builds

Builds run on [EAS](https://docs.expo.dev/eas/). The API key is stored as the EAS environment variable `EXPO_PUBLIC_GOOGLE_BOOKS_KEY`.

```bash
npx eas-cli@latest build --profile development
```

## License

MIT, see [LICENSE](LICENSE).
