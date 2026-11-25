# 🔭 Nearby Scenic Spots & Scouting Map

Luminary's **Nearby Scenic Spots (`🔭 Spots`)** helps photographers discover photography-worthy viewpoints, peaks, waterfalls, rivers, lakes, and historic landmarks around any active or searched location — 100% client-side with zero API keys.

## 1. Scenic Discovery & Strict Filtering
- **Primary Source (OpenStreetMap Overpass API)**: Queries `tourism=viewpoint`, `natural=peak|volcano|cliff|saddle|beach`, `waterway=waterfall|river`, `natural=water` (`lake|pond|reservoir|lagoon`), and `historic=castle|monument|ruins|fort|palace|memorial` within **10 km**, **20 km**, or **35 km**.
- **Fallback (Wikipedia Geosearch)**: Automatically activates if Overpass is unavailable or empty.
- **Photo-Spot Only Filtering**: Strictly excludes transit hubs (metro/train/bus stations, airports), neighborhoods/localities, active city self-names, and non-scenic government/office buildings while preserving photogenic historic forts, palaces, and monuments.

## 2. Spot Cards, Photos & Light Alignment
- **Photos on Every Spot Card**: Fetches real thumbnails via Wikipedia PageImages and Wikimedia Commons Geosearch (concurrency-limited batching). The nearest spot displays a featured banner (`📸 Nearest Featured Spot`), and subsequent cards display lazy-loaded thumbnails.
- **Solar Light Alignment Badges**:
  - **Sunrise Aligned** (orange) / **Sunset Aligned** (blue): Bearing from your location aligns within `±28°` of Sunrise or Sunset azimuth.
  - **Front-Lit AM / PM** (amber): Bearing aligns within `±25°` opposite the sun for even front lighting.
- **1-Click Actions**:
  - **Scout Here**: Loads the spot's exact coordinates into Luminary's solar ephemeris, weather, and exposure engine.
  - **Maps**: Opens Google Maps searching for the actual place name centered at its coordinates.

## 3. Interactive Scouting Map (Leaflet)
Switch to **Map** inside the Nearby Spots modal to:
- View color-coded spot pins alongside **Sunrise (orange)** and **Sunset (blue)** directional rays.
- **Sun-Time Ray Slider**: Scrub across `00:00–23:45` (or tap **Sunrise**, **Noon**, **Sunset**) to preview the exact gold sun-direction ray (`Az° / Alt°`) for any hour of the day.
- **Tap-to-Pin Exact Coordinates**: Tap anywhere on the map to drop a custom pin and click **Scout This Exact Point** to calculate sun angles and weather for that exact vantage point.
