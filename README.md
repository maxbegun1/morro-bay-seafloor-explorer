# Morro Bay 3D Seafloor Explorer

Interactive Three.js 3D viewer of the real **Morro Bay / Central California** subsea seafloor and a 100 km sample fiber-optic cable risk corridor.

- **Bathymetry:** PacIOOS ERDDAP `SRTM30+ v11` (`85 × 176` grid, `-3,953 m` deep ocean to `-2 m` coast)
- **Earthquakes:** USGS Earthquake Catalog (`500` real M2.5+ events, 1996–present)
- **Real Undersea Cables:** TeleGeography Submarine Cable Map v3 (`9` regional systems intersecting the Morro Bay / Grover Beach / San Luis Obispo corridor, clipped to the terrain grid, draped onto the seafloor with landing-point beacons, planned-cable translucency for E2A, and click-to-inspect metadata)
- **Risk Model:** CBRA-style anchor + fishing + seismic/slope frequency-severity model with 10,000-year Monte Carlo simulation

## Controls
- **Real Undersea Cables Toggle:** Show or hide the 9 TeleGeography cable systems and landing-point beacons; click any cable or beacon to inspect its RFS date, length, owners, and landing points
- **Mouse:** Left-drag to orbit · Right-drag to pan · Scroll to zoom
- **Submarine Fly Mode:** `W`/`A`/`S`/`D` move · `Q`/`E` dive/rise · `Shift` faster
- **Ride Cable:** Autopilot glides along the 100 km route showing live segment risk stats
