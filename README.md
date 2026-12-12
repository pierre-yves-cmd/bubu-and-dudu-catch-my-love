# Bubu & Dudu — Catch My Love
Retro LCD Pocket Game No. 01. Catch hearts, strawberries and gifts with the basket. Three misses end the game. GAME A is gentle; GAME B is faster. Every 100 points triggers a love bonus.

## Controls
Left/right arrows, A/Q and D, Space to start/pause, M for sound. Touch and hold the directional buttons on mobile. TIME returns to the clock. Scores are local; no accounts or tracking.

## Development
Use Node 20+ for tests: `npm test`. Serve locally with `python3 -m http.server 8000`, then open http://localhost:8000. No build step.

## Deployment
In Settings > Pages select GitHub Actions, then run the Pages workflow. The app uses relative paths and a service worker for offline play after caching. Test on real iOS and Android devices before release.

## Assets and rights
SVG artwork is original to this implementation. The repository owner has indicated permission to use Bubu and Dudu; independent verification and documentation of the underlying character rights remain necessary. No third-party artwork or audio files are bundled. No license to third-party characters is granted by this repository.

## Status
Initial implementation; browser/device validation and screenshots remain pending.
