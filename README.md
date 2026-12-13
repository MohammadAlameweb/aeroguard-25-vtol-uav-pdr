# AeroGuard-25 — 25 kg Hybrid VTOL Maritime Surveillance UAV (PDR)

Full conceptual aircraft design, 3D parametric lofting, and 3D Vortex-Lattice aerodynamic & longitudinal stability study of a **25 kg Hybrid VTOL Surveillance UAV**, modeled in **NASA OpenVSP 3.57.1** and analyzed with **VSPAERO**.

<img src="aeroguard25_cad_render.png" alt="AeroGuard-25 3D Shaded CAD Model in NASA OpenVSP" width="100%">

## Verified Aerodynamic & Mission Performance
| Parameter | Verified Value |
| :--- | :--- |
| Configuration | High-Wing Twin-Boom H-Tail Hybrid VTOL (4 Lift + 1 Pusher) |
| MTOW / Payload | `25.0 kg` / `4.0 kg` EO/IR Maritime Gimbal |
| Reference Wing Geometry | `b = 3.740 m` · `Sref = 0.997 m²` · `cref = 0.223 m` · `AR = 14.03` |
| Airfoil Loft & Washout | NACA 2412 (Root) → NACA 2410 (Tip), `-2.0°` washout + blended winglets |
| Cruise Condition (500 m ISA) | `24.0 m/s` (`Mach 0.070`, `Re = 4.5×10⁵`, `q = 336.1 Pa`) |
| Peak Aerodynamic Efficiency | **`L/D max = 20.41`** at `AoA = 8.0°` (`CL = 0.9612`, `CDtot = 0.04708`) |
| Cruise Operating Point | `AoA ≈ 5.9°`, `CL = 0.732`, **`L/D ≈ 19.7`**, Drag `12.5 N`, Aero Power `~299 W` |
| Pitch Static Stability | **`Cmα = -0.126 /deg`** (statically stable; CDR recommendation: shift CG aft to `~0.82 m` for `12–18%` MAC static margin) |

## Spanwise Lift Loading (NASA VSPAERO, AoA -4° to +12°)
<img src="aeroguard25_spanwise_load.png" alt="NASA VSPAERO Spanwise Lift Distribution" width="100%">

## Repository Contents
- `AeroGuard25_PDR_Report.pdf` — Formal Preliminary Design Review (PDR) Engineering Report with mission sizing, polar tables, stability diagnosis, and CDR iteration recommendations.
- `AeroGuard25_VTOL.vsp3` — Native NASA OpenVSP 3.57.1 parametric 3D aircraft model.
- `AeroGuard25_VTOL.polar` — Raw 9-point NASA VSPAERO VLM aerodynamic & stability polar output.
- `aeroguard25_cad_render.png` / `aeroguard25_spanwise_load.png` — High-resolution OpenVSP CAD and VSPAERO loading visuals.
