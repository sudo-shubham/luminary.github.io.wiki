# 🧭 Compass Light-Source & Shadow Radar

Luminary's interactive radar combines device orientation sensors with solar geometry to visualize light direction relative to your camera's aim.

## Radar Elements
- **Camera FOV Cone (Blue)**: Shows your active lens field-of-view centered on your camera heading.
- **Sun Vector Marker (Amber)**: Plots current solar azimuth (`0° N`, `90° E`, `180° S`, `270° W`).
- **Shadow Vector Arrow (Slate)**: Shows the opposite direction where shadows fall.
- **Sunrise (`SR`) & Sunset (`SS`) Azimuth Pins**: Orange (`SR`) and rose (`SS`) pins on the outer ring show exact horizon rise/set bearings. Tap **`SR <deg>°`** or **`SS <deg>°`** below the radar to aim the camera directly at either horizon point.

## Lighting Angle Diagnosis
- **Direct Front Light (`0°–20°`)**: Even illumination, minimal texture.
- **45° Side Light / Rembrandt (`30°–60°`)**: Balanced 3D depth and sculptural shadows.
- **90° Hard Cross Light (`75°–105°`)**: Dramatic split lighting for architecture and landscapes.
- **Backlight / Rim Light (`150°–180°`)**: Recommends `+1.0` to `+2.0 EV` compensation or silhouette exposure.
