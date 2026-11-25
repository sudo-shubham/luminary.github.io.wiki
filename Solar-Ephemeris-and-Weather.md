# ☀️ Solar Ephemeris, Weather & Shoot Planning

Luminary uses the NOAA Solar Position Algorithm entirely client-side to compute sun altitude, azimuth, sunrise, sunset, golden hours, and blue hours for any location and date.

## 1. Today & Tomorrow (`+1d`) Planning
- Toggle between **Today** and **Tomorrow (`+1d`)** in the telemetry strip.
- Updates solar ephemeris curves, sunset/sunrise times, hourly cloud layers, and rain forecasts for the selected day.

## 2. Quick-Jump Solar Phase Buttons
Tap **🌅 Sunrise**, **✨ Golden**, **🌇 Sunset**, **🌌 Blue**, or **☀️ Solar Arc** to immediately simulate lighting and camera settings for that exact solar phase, or snap back to live clock time.

## 3. Golden Hour & Sunset Quality Score ("Afterglow Forecast")
Using Open-Meteo hourly low/mid/high cloud layers and precipitation probability (`forecast_days=2`), Luminary scores **Sunrise Light** and **Sunset Light**:
- **Vivid Afterglow (`78–96%`)**: Ideal mid/high-altitude clouds (`25–75%`) with minimal low-level obstruction to catch deep red and gold horizon light.
- **Clean Clear (`~72%`)**: Crisp warm gradient with minimal cloud texture.
- **Moderate Light (`40–64%`)**: Mixed cloud cover.
- **Flat Overcast / Rainy (`15–42%`)**: Dense low clouds or precipitation muting direct horizon glow.

## 4. Rain Forecast & Wet-Weather Warnings
When precipitation is forecast (`isRain`, probability $\ge 35\%$, or $> 0.4\text{mm}$):
- Displays a live **Rain Alert** badge in the telemetry strip and highlights the Solar Card weather pill.
- Surfaces weather-sealing gasket warnings, raindrop shutter tips ($\ge 1/500\text{s}$ freeze vs `1/60s–1/125s` streaks), and **Clear UV / Protector** filter guidance.

## 5. 1-Click Calendar Shoot Export (`.ics`)
Click **Add to Calendar** in the Solar Ephemeris card to download an RFC 5545 `.ics` invite containing exact UTC start/end times, GPS coordinates (`GEO`), Sun azimuth, Afterglow score, weather summary, gear, and recommended exposure settings.

## 6. 24-Hour Hourly Sky & Rain Timeline
Directly below the Afterglow Forecast, Luminary renders an interactive **24H SKY & RAIN** bar strip for the selected day (Today or Tomorrow `+1d`):
- **Color-coded bars**: Clear (`emerald`), Mixed/Cloudy (`amber`/`slate`), Rain risk (`sky`), with amber dots marking **Golden & Blue Hour** windows.
- **Tap any hour bar** to jump the Solar Arc and exposure engine to that exact hour (`00:00–23:00`) so you can scout the clearest window of the day.
