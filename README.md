# Family Weather Watch

A first working, installable-web-app prototype for a private multi-location weather dashboard.

## Included
- Card and compact-list views
- Add places by city/town/ZIP search
- Rename and remove saved places
- Current conditions, feels-like temperature, humidity, wind
- Hourly temperature and precipitation probability
- 7-day high/low and precipitation probability
- Active U.S. National Weather Service alerts for each saved location
- Map pins for saved locations
- RainViewer radar layer
- Saved locations stored locally in this browser/device

## Run it
For a quick local preview, open `index.html` in a modern browser. Weather and map services require an internet connection. The installable app features (service worker and Add to Home Screen) require the files to be hosted on HTTPS.

### Free hosting option: GitHub Pages
1. Create a free GitHub account and a new public repository named `family-weather-watch`.
2. Upload the files in this folder to the repository root.
3. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site. Open its HTTPS URL in Chrome on your Samsung phone.
5. In Chrome, tap **⋮ → Add to Home screen** (or **Install app**, if offered).

## Important limitations
- Weather data comes from Open-Meteo; U.S. alerts come from the National Weather Service; radar tiles come from RainViewer; map tiles come from OpenStreetMap.
- The app checks active NWS alerts when it is opened or manually refreshed. It does not provide background/push alerts while closed. Do not rely on it as your sole emergency-warning system; keep Android Wireless Emergency Alerts enabled.
- NWS alerts are U.S.-only. Forecast and map services may be subject to their providers' availability and terms.
- Saved locations are stored in browser local storage on this device. Clearing browser data removes them.
- This prototype does not track family members or access their phones.
