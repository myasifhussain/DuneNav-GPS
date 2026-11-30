# DuneNav GPS starter

This is an iPhone-friendly PWA prototype.

## Configure Mapbox
1. Open `index.html` in a text editor.
2. Replace `PASTE_YOUR_MAPBOX_PUBLIC_TOKEN_HERE` with your Mapbox public `pk.` token.
3. Restrict the token in Mapbox account settings before production deployment.

## Run / install
Host the folder on an HTTPS website. Open that HTTPS address in iPhone Safari, then Share > Add to Home Screen.
Geolocation requires HTTPS (or localhost). The map requires internet in this prototype.

## Current prototype features
- Mapbox satellite-streets map centred on the UAE
- Browser geolocation and live marker
- Track recording while the page is open
- Waypoints during the current session
- GPX export

## Important limitations
- This web prototype does NOT provide offline satellite map downloads.
- Its track/waypoint data is session-only until exported.
- For reliable background GPS recording, durable local storage, and licensed offline map regions, build a native iOS app using SwiftUI, Core Location, and Mapbox Maps SDK / TileStore.
- Do not cache or redistribute Mapbox tiles outside the provider's permitted offline APIs and terms.
