# Ventilated Automotive Disc Brake Rotor — Thermal-Structural Analysis & 3D CAD

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![CAD](https://img.shields.io/badge/CAD-SolidWorks%20%7C%20STL-lightgrey)
![Analysis](https://img.shields.io/badge/FEA-ANSYS%20Ready-orange)
![License](https://img.shields.io/badge/License-MIT-green)

Analytical thermal-structural comparison and parametric 3D geometry for a **300 mm front automotive disc brake rotor**, comparing **Solid vs. Ventilated (24 radial cooling vanes)** designs across three engineering materials:

1. **Gray Cast Iron (FG260)** — industry benchmark for thermal stability and damping
2. **Stainless Steel (AISI 420)** — corrosion-resistant option with higher stiffness
3. **Aluminum MMC (Al-SiC)** — lightweight high-conductivity composite alternative

This repository serves as a reproducible **pre-FEA analytical baseline** plus **GitHub-viewable 3D `.stl` CAD models** and a complete **SolidWorks & ANSYS replication guide**.

---

## Project Structure

```text
disc-brake-rotor-analysis/
├── README.md
├── requirements.txt
├── LICENSE
├── src/
│   ├── thermal_structural_analysis.py   # Braking energy, transient temp, stress & FoS model
│   └── generate_rotor_stl.py            # Pure-Python parametric 3D binary STL generator
├── cad/
│   ├── solid_rotor_300mm.stl            # 300 mm solid rotor mesh (GitHub 3D viewer ready)
│   └── ventilated_rotor_300mm.stl       # 300 mm ventilated rotor with 24 radial vanes
└── results/
    ├── summary_results.csv              # Computed metrics for all 6 design variants
    ├── temperature_vs_time.png          # 100→0 km/h stop + cooldown curve (0–20 s)
    ├── material_comparison.png          # Peak temp, Von Mises stress & FoS comparison
    └── rotor_geometry_overview.png      # 2D front view & radial cross-section schematic
```

---

## Rotor Geometry & Braking Scenario

| Parameter | Value |
| --- | --- |
| Outer Diameter (OD) | `300 mm` |
| Swept Pad Track ID | `190 mm` (`R95 mm` inner, `R150 mm` outer) |
| Single-Side Swept Area | `423.3 cm²` |
| Total Disc Thickness | `24 mm` (Ventilated: two `7.5 mm` cheeks + `9 mm` channel) |
| Cooling Vanes | `24` straight radial vanes |
| Vehicle Mass | `1,500 kg` (mid-size sedan) |
| Emergency Stop | `100 km/h → 0 km/h` in `3.5 s` |
| Front Axle Bias / Heat Partition | `70%` front bias, `88%` heat into rotor |
| Ambient Temperature | `30 °C` |

### Key Analytical Energy Figures
- **Total Vehicle Kinetic Energy:** `578.7 kJ`
- **Energy Absorbed per Front Rotor:** `178.2 kJ`
- **Average Braking Power per Rotor:** `50.93 kW`
- **Average Heat Flux (Both Faces):** `0.601 MW/m²`

![Rotor Geometry Overview](results/rotor_geometry_overview.png)

---

## Analytical Results (100 → 0 km/h Emergency Stop)

All numbers below are computed directly by `src/thermal_structural_analysis.py` and exported to `results/summary_results.csv`.

| Material | Geometry | Active Mass (kg) | Peak Temp (°C) | Temp at 20 s (°C) | Est. Von Mises Stress (MPa) | Factor of Safety |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| **Gray Cast Iron (FG260)** | Solid | 7.32 | 141.1 | 81.5 | 80.5 | **3.23** |
| **Gray Cast Iron (FG260)** | Ventilated | 4.57 | 164.4 | 106.6 | 97.5 | **2.67** |
| **Stainless Steel (AISI 420)** | Solid | 7.87 | 163.8 | 77.9 | 172.4 | **2.00** |
| **Stainless Steel (AISI 420)** | Ventilated | 4.92 | 184.1 | 101.6 | 198.6 | **1.74** |
| **Aluminum MMC (Al-SiC)** | Solid | 2.87 | 135.0 | 103.0 | 114.0 | **2.54** |
| **Aluminum MMC (Al-SiC)** | Ventilated | 1.79 | 172.9 | 135.2 | 155.3 | **1.87** |

### Engineering Takeaways
- **Single-stop vs. repeated stops:** For one short `3.5 s` emergency stop, the **solid rotor** shows a lower peak surface temperature (`141.1 °C` vs. `164.4 °C` for FG260) because its greater thermal mass absorbs the initial heat spike. In repeated braking or downhill use, the **ventilated rotor** dissipates heat much faster thanks to its higher convective coefficient (`78` vs. `48 W/m²·K`) and `1.62×` cooling surface area.
- **Material trade-off:** **Gray Cast Iron (FG260)** achieves the lowest thermal stress (`80.5–97.5 MPa`) and highest Factor of Safety (`2.67–3.23`) because of its low elastic modulus (`110 GPa`) combined with strong conductivity (`48 W/m·K`). **AISI 420** runs hottest due to low conductivity (`24.9 W/m·K`) and develops the highest thermal stress (`198.6 MPa`). **Al-SiC MMC** cuts active rotor mass by ~61% compared to cast iron while staying above `FoS = 1.8`, making it attractive for unsprung-mass reduction.

![Temperature vs Time](results/temperature_vs_time.png)
![Material Comparison](results/material_comparison.png)

> **Scope note:** These results use a first-order 1D analytical lumped + semi-infinite surface-flash model for early design screening. Use them to validate boundary conditions when running full 3D coupled **Transient Thermal → Static Structural** FEA in ANSYS.

---

## How to Run Locally

```bash
pip install -r requirements.txt
python src/thermal_structural_analysis.py
python src/generate_rotor_stl.py
```

---

## SolidWorks & ANSYS Replication Checklist

To pair this analytical baseline with full 3D FEA screenshots:

1. **SolidWorks CAD:**
   - Revolve the radial cross-section (`OD Ø300 mm`, swept track `ID Ø190 mm`, hub bore `Ø68 mm`, total thickness `24 mm`).
   - Add 5 lug bolt holes on `PCD 114.3 mm` (`Ø14 mm`).
   - For the ventilated variant, create two `7.5 mm` cheeks separated by a `9 mm` gap and pattern `24` straight radial vanes (`4.4 mm` wide).
   - Export as `.STEP` for clean ANSYS import.
2. **ANSYS Transient Thermal:**
   - Apply **Heat Flux** on both swept friction faces: `P(t)` tapering linearly from `1.202 MW/m²` at `t = 0 s` to `0` at `t = 3.5 s`.
   - Apply **Convection** on exposed surfaces (`48 W/m²·K` solid, `78 W/m²·K` ventilated vanes, ambient `30 °C`).
   - Initial temperature: `30 °C`, total time `20 s`.
3. **ANSYS Static Structural (Coupled):**
   - Import temperature distribution at peak time (`~2.0–3.5 s`).
   - Add **Fixed Support** on the 5 lug-bolt inner faces and hub bore.
   - Apply **Moment (Braking Torque)** on the swept faces and **Rotational Velocity** corresponding to `100 km/h` (`~88 rad/s`).
   - Evaluate Total Deformation, Equivalent (Von Mises) Stress, and Factor of Safety, then compare against `results/summary_results.csv`.

---

## License

MIT License — see [LICENSE](LICENSE).
