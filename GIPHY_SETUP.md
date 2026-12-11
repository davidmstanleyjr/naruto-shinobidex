# ShinobiDex — GIF Edition

This is an experimental branch. The production `main` branch remains unchanged.

## Preview

Deploy this branch as a Vercel preview, or run `python -m http.server 8000` and open localhost:8000.

## Enable GIPHY

1. Visit https://developers.giphy.com/dashboard/ and create a web API key.
2. Open the GIF Edition preview.
3. Paste your key into the **GIPHY API key** field and select **ENABLE GIFS**.
4. Animated GIFs are fetched directly from GIPHY's Search API, searching `Naruto <character name>` for each displayed character. GIFs are attributed to GIPHY.

The key is stored in the current browser tab's `sessionStorage`, not in the GitHub repository. **Do not commit an API key.** The GIPHY Search API requires a key, and beta keys are rate-limited (100 requests/hour); loading many character cards can exhaust the limit. The app limits concurrent GIF lookups to two and caches results in memory. Character records continue to come from Dattebayo. When no GIF is found or a request fails, the existing static character image remains.

GIPHY matches are best-effort and may depict a different character. Review attribution and GIPHY's terms before public launch. This is a separate version rather than a replacement for the production site.
