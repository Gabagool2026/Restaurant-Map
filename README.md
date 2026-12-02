# Conroe Restaurant Map

Interactive map of highly-rated restaurants in Conroe, Texas.

**Filters available:**
- Minimum Google rating
- Minimum Yelp rating
- Minimum Google review count
- Minimum Yelp review count

Built with Leaflet.js + OpenStreetMap (completely free).

## How to use

1. Open `index.html` in a browser, or
2. Enable GitHub Pages on this repository (Settings → Pages → Deploy from main branch)

## Data

Restaurant data lives in `restaurants.json`. Ratings are approximate based on public data as of late 2026 and will change over time. Edit the JSON to add or update restaurants.

## Criteria used

Restaurants with Google rating > 4.5 **and** Yelp rating > 4.5, with at least 25 reviews on each platform (where data was available).
