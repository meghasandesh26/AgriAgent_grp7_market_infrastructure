# AgriAgent Dashboard

A browser dashboard covering all 35 questions from `farmers questions.docx`.

## Open it

1. Double-click `index.html`. It opens in your default browser.
2. For the most reliable live API behavior, run a small local server from this folder:
   - Python: `python -m http.server 8000`
   - Open `http://localhost:8000` in a new browser tab.

No build step is required. Chart.js is loaded from a CDN, so charts need an internet connection.

## Data and boundaries

- Live market rates: Mandi API (`https://mandi-api.onrender.com/v1`).
- Official market documentation: `https://mandi-api.vercel.app/`.
- Electricity references: National Power Portal and CEA links from the supplied file.
- If the Mandi API is unreachable or browser CORS blocks it, the dashboard visibly switches to **Reference mode**. Reference figures are examples and are never labelled live.
- Forecasts are transparent estimates, not official forecasts.
- Demand uses a proxy because the named market API does not provide complete consumer-demand data.
- CEA/NPP do not provide district feeder hours or pump schedules through the linked public pages; the dashboard directs farmers to their local ESCOM.
- Warehouse directory capacities are listed capacities, not real-time vacant space.

## Files

- `index.html` - dashboard structure
- `styles.css` - responsive visual design
- `app.js` - API calls, calculations, charts and interactions
