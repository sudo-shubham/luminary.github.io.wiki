# ⚙️ Exposure Engine & Shooting Modes

At the heart of Luminary is a physics-based exposure engine that resolves the relationship between scene illumination (Exposure Value / EV), optical depth of field, motion capture, and sensor sensitivity.

## 1. Tactile Dials & Priority Locks (`M`, `A`, `S`, `P`, `AUTO`, `AE-L`)
- **Aperture (`f/1.4` to `f/22`)**: Controls depth of field and optical sharpness.
- **Shutter Speed (`30s` to `1/4000s`)**: Monitors safe handheld reciprocal limits based on focal length and crop factor.
- **ISO (`100` to `25600`)**: Prioritizes base ISO for maximum dynamic range and minimal noise.
- **Locks (`Av` / `Tv` / `M` / `AE-L`)**: Lock any combination of dials while unlocked parameters auto-balance to hit target EV.

## 2. Viewfinder EV Meter (`-3` to `+3 EV`)
- **Balanced (`0.0 EV`)**: Exposure triangle matches current ambient lighting.
- **Underexposed (`< 0 EV`)**: Advises wider aperture, slower shutter (or tripod), or higher ISO.
- **Overexposed (`> 0 EV`)**: Suggests narrower aperture, faster shutter, or Neutral Density (ND) filters.

## 3. 7 Specialized Photography Modes
1. **🏔️ Landscape**: Targets optical sweet spot (`f/8–f/11`), base ISO 100, and hyperfocal sharpness.
2. **🧑 Portrait**: Wide apertures (`f/1.8–f/2.8`) with Eye-AF guidance for background separation.
3. **🚶 Street**: Zone-focus geometry (`f/5.6–f/8`) with snappy baseline shutter (`1/250s+`).
4. **⚡ Action / Sports**: High-speed shutter thresholds (`1/1000s–1/2000s`) with continuous `AF-C`.
5. **✨ Lowlight / Night**: Balances urban night scenes (`EV 2–6`) with tungsten WB (`3200K–3600K`).
6. **🌌 Astrophotography**: Applies the crop-adjusted **500-Rule** (`500 / (Focal Length × Crop Factor)`), wide-open aperture, elevated ISO, and `4000K` astro-neutral WB.
7. **🌊 Silk / Long Exposure**: Extended shutters (`1s–30s`) with ND filter stop recommendations (`ND8`, `ND64`, `ND1000`).

## 4. Optical Depth of Field & Hyperfocal Engine
$$H = \frac{f^2}{1000 \cdot N \cdot c}$$

Where $f$ is focal length (mm), $N$ is f-number, and $c$ is the sensor's Circle of Confusion ($0.029 / \text{cropFactor}$).
- **Near Limit:** $D_n = \frac{s \cdot H}{H + s}$
- **Far Limit:** $D_f = \frac{s \cdot H}{H - s}$ (or $\infty$ when $s \ge H$)
- Tap **Snap Hyperfocal** to set focus distance $s = H$ for maximum sharpness from $H/2$ to $\infty$.
