# Where the Heart Leads
A cozy pixel-adventure RPG starring Ellie and Nel. First playable village: Willow Home.

## Play the browser version
Run `node scripts/build.cjs` and `python -m http.server 8080 -d dist`. Open http://localhost:8080. Use WASD/arrows or the on-screen D-pad; hold Shift or Run; press E or Interact. The game has free movement, collision, a four-quest memory trail and a reunion. Local saves are per device/browser.

## Android
Install dependencies with `npm install`, then `npx expo install --fix`, then `npm start`. Scan the development QR code in a compatible Expo Go (SDK 56). The Android shell embeds the same HTML canvas game offline; native release/APK and device testing remain separate milestones. Web does not require Expo or an APK.

## Assets
Small original Ellie, Nel, tree, and frog preview sprites are included in the game source. Full-resolution animation frames can be added under `assets/frames/{ellie-walk,nel-walk,nel-run,nel-emotions,tree-wind,frog-hop,grass-wind,pond-ripple}/00.png` and so on, using our generated asset kit. The build script embeds available frames. No external services, accounts or analytics. This repository is currently public; do not commit secrets or private photos.

## UI
Dark forest-green HUD, warm lantern-gold accents, monospace typography, responsive game viewport and accessible touch controls.

## Status
First playable foundation, not the complete open world. Future: additional maps, four-direction character art, dialogue branches, animal behaviors, crafting, dynamic weather, synchronized saves and Android release.