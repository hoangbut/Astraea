# 🛰️ Astraea — NASA SPHEREx & Planet X Interactive Sky Map & Cosmic Motion Explorer

**Astraea** is an interactive infrared sky explorer, real **Multi-Extension FITS** analyzer, and multi-epoch **Cosmic Motion Animation** workbench built by **UAI Club** for the [NASA Space Apps Challenge 2026: Planet X and SPHEREx](https://www.spaceappschallenge.org/2026/challenges/planet-x-and-spherex/).

It connects directly to the **[NASA/IPAC IRSA SPHEREx Archive](https://irsa.ipac.caltech.edu/Missions/spherex.html)** (SIAv2 `spherex_dr1` / `spherex_qr3` observations, the 9.92M-source **SPLICES** catalog, and Level-2 calibrated FITS cutouts) together with **CDS Sesame** and **Harvard/CDS SIMBAD TAP** for unified celestial lookup.

---

## 🧭 Table of Contents

- [System Architecture](#-system-architecture)
- [Key Features](#-key-features)
- [Real IRSA Dataset & 5 NASA Benchmark Targets](#-real-irsa-dataset--5-nasa-benchmark-targets)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Backend REST API Reference](#-backend-rest-api-reference)
- [Verification & Diagnostics](#-verification--diagnostics)
- [Project Structure](#-project-structure)
- [Keyboard Shortcuts & Quick Demo Tips](#-keyboard-shortcuts--quick-demo-tips)
- [Data Sources & References](#-data-sources--references)

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    subgraph Client["Web Client (HTML5 Canvas + Vanilla JS)"]
        UI["index.html & css/styles.css"]
        Sky["sky-engine.js (Slerp Camera, Pan/Zoom, Shader)"]
        FitsJS["fits-parser.js (Binary FITS Parser)"]
        Motion["cosmic-motion.js & gif-encoder.js"]
    end

    subgraph Backend["Python Backend (FastAPI + Astropy + NumPy)"]
        API["backend/main.py (Port 8080)"]
        IRSA["backend/services/irsa_client.py"]
        Targets["backend/targets.py & 100 Samples JSON"]
        Cache["Local Disk Cache (backend/cache/)"]
    end

    subgraph External["Live Astronomical Services"]
        SIA["NASA/IPAC IRSA SIAv2 & IBE Cutouts"]
        SPLICES["NASA IRSA Gator (SPLICES 9.92M)"]
        SIMBAD["CDS Sesame & SIMBAD TAP"]
    end

    Client <-->|"REST API & Binary FITS"| API
    API --> IRSA
    API --> Targets
    IRSA <--> Cache
    IRSA <-->|"Live Query"| SIA
    IRSA <-->|"Cone Search"| SPLICES
    IRSA <-->|"Name / Reverse Lookup"| SIMBAD
```

---

## ✨ Key Features

### 1. Dual-Mode Celestial Search & 3-Tier Canonical Resolution
- **Beginner-Friendly Search:** Instant curated catalog dropdown (**Top Picks**, 0 ms lookup) grouped into *100 IRSA SPHEREx Samples*, *NASA Benchmarks (5)*, *Planet X Candidates*, *Cosmic Wonders*, and *Brown Dwarfs*, plus free-text name search (supporting common names, `SPLICES`, `2MASS`, and `Gaia DR3` IDs).
- **Expert Coordinate Input (`RA`, `Dec`, `FOV`):**
  - **`RA`:** Accepts decimal degrees (`0° → 360°`) or sexagesimal HMS (`03h 47m 21s`) with live range validation.
  - **`Dec`:** Accepts decimal degrees (`-90° → +90°`) or DMS (`+11d 57m 50s`).
  - **`FOV`:** Preset zoom levels (`0.05°` to `20°`) synchronized with a logarithmic zoom slider (`0.02° → 60°`), warning automatically at the SPHEREx optical resolution floor (`6.2 arcsec/pixel`).
- **Unified 3-Tier Lookup (`/api/astro/reverse` & `/api/astro/resolve`):**
  1. 100 real NASA IRSA SPHEREx samples & 5 NASA Benchmark Targets (matching both J2000 reference positions and proper-motion-propagated coordinates).
  2. Live **NASA/IPAC IRSA Gator** cone search against `splices` (The SPHEREx Target List of Ice Sources, 9.92M sources).
  3. Live **CDS Sesame** and **Harvard/CDS SIMBAD TAP** — guaranteeing identical canonical metadata whether searching by name or coordinates.

### 2. Interactive Sky Map & 102-Band Infrared Processing
- **Smooth Camera Fly-to:** Spherical linear interpolation (**Slerp**) with a parabolic zoom arc, full mouse **Pan** & **Zoom**, double-click coordinate selection, equatorial `RA/Dec` grid overlay, target reticle, and toggleable floating HUD card.
- **Real-Time Image & Spectral Controls:** Live **Brightness**, **Contrast**, **Auto-Contrast**, **Zodiacal Light (`ZODI`) subtraction**, and continuous scrubbing across **102 infrared spectral bands (`0.75–5.0 µm`)** spanning SPHEREx detector arrays `D1–D6`.

### 3. Live Multi-Extension FITS Decoder & Inspector HUD
- Queries live **NASA/IPAC IRSA SIAv2** (`spherex_dr1`, `spherex_qr3`) and retrieves real Level-2 **Multi-Extension FITS** cutouts from NASA IRSA IBE.
- **Smart Bandwidth Optimization:** Automatically serves a `compact` FITS payload (~85 KB, stripping the ~3.85 MB `EPSF` table while keeping exact 2880-byte FITS block alignment) for fast browser rendering, while allowing one-click download of the untouched **full NASA `.fits` file** (`mode=full`) or a `.png` snapshot.
- **Full 6-HDU Scientific Inspection (`PRIMARY`, `IMAGE`, `FLAGS`, `VARIANCE`, `ZODI`, `WCS-WAVE` / `EPSF`):**
  - Custom client-side binary IEEE-754 Big-Endian FITS parser (`js/fits-parser.js`) paired with server-side **Astropy + NumPy** telemetry (`/api/irsa/analyze`).
  - **Quality Flag Auditing (`FLAGS` Bitmask):** Flags cosmic rays and saturated pixels alongside an interactive 102-channel spectral plot.

### 4. Dual-Epoch (`T1` vs `T2`) & High-Visibility Dual View Modes
- **Detector Band Filter (`D1–D6`) & Epoch Pairing:** Filter frames by SPHEREx detector, pick **Baseline (`T1`)** and **Follow-up (`T2`)** epochs, or click **Auto Max Baseline** to automatically select the longest temporal span `Δt` (days & years) with side-by-side `140×140px` FITS previews.
- **Enlarged Comparison Modal:** Uses crisp `pixelated` nearest-neighbor rendering (zero blur) with **`1x` / `1.5x` / `2x`** magnification:
  - **Side-by-Side Split View (`440×440px` each):** Synchronized cursor crosshairs across `T1` and `T2` with live per-pixel surface brightness (`MJy/sr`) comparison.
  - **Blink Comparator (`540×540px`):** Clyde Tombaugh-style alternating flicker (`0.5–4.0 Hz`) to immediately spot moving objects against stationary background stars.

### 5. Cosmic Motion Animation (All Real Observation Epochs)
- Animates **100% real NASA IRSA Observation Epochs** (`/api/irsa/epochs`) in strict chronological MJD order — **zero synthetic or AI-interpolated frames**.
- **Dual Transition Modes:** `Blink (100% Real)` direct cut and `Cross-Fade (35%)` with a mandatory `VISUAL CROSS-FADE (NON-OBSERVATIONAL TRANSITION)` disclosure banner.
- **Dual Synchronized Timelines:**
  - **Physical Timeline:** Proportional to true MJD timestamps, explicitly shading observation **Data Gaps** (`≥ 30 days`, e.g., ~6-month survey gaps).
  - **Discrete Step Slider (`step = 1`):** Snaps strictly to existing observation epochs.
- **WCS North-Up Alignment & Difference Layer (`I_diff`):** Computes WCS-registered difference frames `I_diff = I(Epoch_i) - I(Baseline)` via Astropy (`/api/irsa/diff`) to highlight positive/negative **dipole** signatures of fast-moving sources.
- **Direct Client-Side Video & GIF Export:** Exports directly from HTML5 Canvas to **WebM** (`MediaRecorder`) and **GIF89a** using a zero-dependency pure-JS LZW encoder (`js/gif-encoder.js`).

### 6. URL State Synchronization & Storytelling UI
- **Shareable URL State (`300ms` debounce + `history.replaceState`):** Syncs `?ra=...&dec=...&fov=...&band=...&target=...` (plus `view=motion&det=...&epoch=...`) so collaborators open the exact sky view and epoch.
- **Storytelling Modules:** Includes built-in *Cosmic Playlists* & *Autoplay Tour* modules (`index.html`, `js/curated-data.js`, `js/app.js`) as well as a standalone Next.js 16 concept app (**Astraea — Celestial Storyteller**) under `frontend/`.

---

## 🧪 Real IRSA Dataset & 5 NASA Benchmark Targets

The project ships with **100 real celestial samples** (`backend/data/spherex_100_samples.json` and `js/spherex-100-samples.js`) combining **5 NASA Benchmark Targets** and **95 real sources pulled from NASA IRSA SPLICES**, verified at **100/100 PASS** for exact coordinate/name lookup consistency (`backend/data/test_100_samples_report.json`).

| Target Key | Object Name | Category / Test Case | ICRS Coordinates (`RA`, `Dec`) | Proper Motion (`pmRA`, `pmDec`) | Recommended Detectors |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `barnard` | **Barnard's Star** | High Proper Motion Star *(Proper Motion)* | `269.452077°`, `+4.693365°` *(J2000)* | `-0.8015"`, `+10.3624"` /yr | `D5`, `D6` |
| `eps_ind_b` | **Epsilon Indi B** | Binary Brown Dwarf System *(T1 + T6)* | `331.044147°`, `-56.782844°` *(J2000)* | `+3.9614"`, `-2.5383"` /yr | `D5`, `D6` |
| `wise0855` | **WISE 0855-0714** | Fast-Moving Y-type Brown Dwarf *(~250 K)* | `133.795129°`, `-7.245147°` *(J2010.5)* | `-8.118"`, `+0.680"` /yr | `D5`, `D6` |
| `rw_aur` | **RW Aurigae** | T Tauri Variable Star *(Variable Star)* | `76.956526°`, `+30.401438°` *(J2000)* | `+0.003"`, `-0.024"` /yr | `D1–D6` |
| `r_dra` | **R Draconis** | Mira Cet Variable Star *(Variable Star)* | `248.167611°`, `+66.754979°` *(J2000)* | `-0.006"`, `-0.033"` /yr | `D1–D6` |

---

## 🛠️ Tech Stack

- **Backend:** Python 3.10+, FastAPI, Uvicorn, Astropy (`astropy.io.fits`, `astropy.wcs`, `astropy.time`, `astropy.io.ascii`), NumPy, HTTPX, Pydantic.
- **Primary Web App (Repository Root):** HTML5, CSS3, Vanilla JavaScript ES6+ (HTML5 Canvas 2D, custom binary FITS parser, custom GIF89a LZW encoder, `MediaRecorder` WebM capture, optional Aladin Lite v3 support).
- **Standalone UI Concept (`frontend/`):** Next.js 16, React 19, TypeScript, Tailwind CSS v4, shadcn/ui (*Astraea — Celestial Storyteller*).

---

## 🚀 Getting Started

### Prerequisites
- **Python 3.10+** (Python 3.12 recommended)
- Internet access for live queries to NASA/IPAC IRSA, CDS Sesame, and SIMBAD TAP (queried results are automatically cached under `backend/cache/`)

### 1. Run the Main Application (Python FastAPI + Interactive Sky Map)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/hoangbut/demo_uai_nasa_challenge.git
   cd demo_uai_nasa_challenge
   ```

2. **Create a virtual environment & install dependencies:**
   ```powershell
   # Windows (PowerShell)
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
   ```bash
   # macOS / Linux
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Start the backend server:**
   ```bash
   python run_backend.py
   ```
   *(Or launch via Uvicorn directly: `uvicorn backend.main:app --host 0.0.0.0 --port 8080`)*

4. **Open in your browser:**
   - **Main Application:** `http://localhost:8080`
   - **Interactive API Docs (Swagger UI):** `http://localhost:8080/docs`
   - **Health Check:** `http://localhost:8080/api/health`

### 2. Optional: Run the Standalone Next.js Concept UI (`frontend/`)

The `frontend/` directory contains an independent Next.js storytelling concept (**Astraea — Celestial Storyteller**):
```bash
cd frontend
pnpm install
pnpm dev
```

---

## 📡 Backend REST API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Reports backend status, Python / Astropy / NumPy versions, and loaded sample counts. |
| `GET` | `/api/samples` | Returns all **100 real NASA IRSA SPHEREx samples** (`splices` + Benchmarks). |
| `GET` | `/api/targets` | Returns the 5 NASA Benchmark Targets with proper motion propagated to `mjd` (default `61000.0`). |
| `GET` | `/api/targets/resolve` | Resolves a target name or alias against the 5 NASA Benchmark Targets (`?q=...`). |
| `GET` | `/api/astro/reverse` | 3-tier reverse coordinate lookup: 100 SPHEREx Samples → Live IRSA SPLICES → SIMBAD TAP (`?ra=&dec=&radius=`). |
| `GET` | `/api/astro/resolve` | Canonical object name resolver across 100 SPHEREx Samples, CDS Sesame, and SIMBAD TAP (`?q=...`). |
| `GET` | `/api/irsa/sia` | Queries NASA/IPAC IRSA SIAv2 for SPHEREx Level-2 spectral images (`format=csv` or `json`). |
| `GET` | `/api/irsa/cutout` | Fetches & caches real Multi-Extension FITS cutouts from NASA IRSA IBE (`mode=compact` or `mode=full`). |
| `GET` | `/api/irsa/analyze` | Server-side Astropy + NumPy analysis (WCS pixel coordinates, peak flux, ZODI, variance, SNR, FLAGS, HDU list). |
| `GET` | `/api/irsa/epochs` | Returns chronologically sorted real Observation Epochs, MJD timeline ratios, Data Gaps, and motion metadata. |
| `GET` | `/api/irsa/diff` | Computes WCS-aligned difference images `I_diff = I_2_aligned - I_1` and detects moving-source dipoles. |

---

## ✅ Verification & Diagnostics

Automated verification scripts are available in `backend/diagnostics/`:

```bash
# 1. Cosmic Motion Animation end-to-end suite (/api/irsa/epochs, /api/irsa/diff, DOM/CSS/JS wiring)
#    (Uses FastAPI TestClient; no separate server instance required)
python backend/diagnostics/test_cosmic_motion.py

# 2. Dual-Epoch (T1 vs T2), detector coverage (D1..D6) & proper motion shift verification
python -m backend.diagnostics.test_dual_epoch

# 3. Dual View Modes verification across 10 real SPHEREx samples
python backend/diagnostics/test_10_samples_dual_view.py

# 4. Live NASA IRSA SIAv2 provenance audit for all 5 NASA Benchmark Targets
python -m backend.diagnostics.audit_benchmark_targets

# 5. Live HTTP E2E verification for all 100 samples + out-of-sample SPLICES/SIMBAD queries
#    (Requires the backend server running on http://localhost:8080)
python -m backend.diagnostics.test_100_samples
```

---

## 📁 Project Structure

```text
.
├── index.html                           # Primary web app UI (Search Bar, Sky Map Canvas, Inspector HUD, Modals)
├── css/
│   └── styles.css                       # NASA Mission Control styling, Dual View & Cosmic Motion Player UI
├── js/
│   ├── app.js                           # Main controller (Search, Sky Map, Inspector, Dual View, URL State Sync)
│   ├── sky-engine.js                    # Interactive 2D Canvas sky engine, Slerp fly-to, Pan/Zoom & shaders
│   ├── fits-parser.js                   # Client-side binary Multi-Extension FITS parser & scientific renderer
│   ├── cosmic-motion.js                 # Multi-epoch Cosmic Motion player (Physical Timeline, WCS, I_diff, Export)
│   ├── gif-encoder.js                   # Zero-dependency pure-JS animated GIF89a (LZW) encoder
│   ├── validator.js                     # RA/Dec (HMS/DMS) & FOV validator, converter & reverse lookup helper
│   ├── curated-data.js                  # Curated targets, 102-band spectral generator & Cosmic Playlists data
│   └── spherex-100-samples.js           # Client bundle of 100 real NASA IRSA SPHEREx samples
├── backend/
│   ├── main.py                          # FastAPI application serving 11 REST endpoints & static assets
│   ├── targets.py                       # 5 NASA Benchmark Targets & astrometric proper-motion propagation
│   ├── services/
│   │   └── irsa_client.py               # IRSA SIAv2/IBE/Gator SPLICES, Sesame/SIMBAD, Astropy analysis & WCS diff
│   ├── data/
│   │   ├── irsa_splices_raw.json        # Raw catalog rows fetched from NASA IRSA Gator (catalog=splices)
│   │   ├── spherex_100_samples.json     # Normalized 100 real SPHEREx samples dataset
│   │   └── test_100_samples_report.json # E2E verification report (100/100 PASS)
│   └── diagnostics/                     # Dataset builder & automated verification suites
├── docs/
│   └── SPECIFICATION.md                 # Project specification (Data analysis, Interactive Sky Map & Multi-Epoch design)
├── frontend/                            # Standalone Next.js 16 + React 19 UI concept ("Astraea — Celestial Storyteller")
├── run_backend.py                       # Main entrypoint launching FastAPI on http://localhost:8080
├── requirements.txt                     # Python dependencies
├── .gitignore                           # Excludes local caches, virtualenvs, __pycache__ & node_modules
└── README.md                            # Project documentation
```

---

## ⌨️ Keyboard Shortcuts & Quick Demo Tips

- **`Enter`**: Execute object name or `RA / Dec / FOV` search.
- **`I`**: Toggle the floating target HUD card on the sky map.
- **`Double-Click` on `T1 FITS` or `T2 FITS`** (Inspector panel): Open the enlarged **Side-by-Side / Blink / Cosmic Motion** comparison modal.
- **`Space`** (inside the comparison modal): Play / Pause the *Blink Comparator* or *Cosmic Motion Animation*.
- **`ESC`**: Close the comparison modal.
- **Recommended Demo Walkthrough:**
  1. Select **Barnard's Star**, open **🎬 Cosmic Motion**, and toggle **🔬 `I_diff` Overlay** to observe its `10.36"/yr` proper motion and clear positive/negative **dipole** across the ~6-month survey gap.
  2. Select **136199 Eris** to inspect **Cosmic Ray quality flagging (`FLAGS: 0x0010`)**.
  3. Select **WISE 0855-0714** and sweep the spectral slider to **`4.5 µm` (Detector D6)** to view the thermal emission peak of an ultra-cold (`~250 K`) Y-type brown dwarf.

---

## 📚 Data Sources & References

- **NASA/IPAC IRSA SPHEREx Archive:** [https://irsa.ipac.caltech.edu/Missions/spherex.html](https://irsa.ipac.caltech.edu/Missions/spherex.html)
- **NASA Space Apps Challenge 2026 — Planet X and SPHEREx:** [https://www.spaceappschallenge.org/2026/challenges/planet-x-and-spherex/](https://www.spaceappschallenge.org/2026/challenges/planet-x-and-spherex/)
- **CDS Strasbourg (Sesame & Aladin Lite v3):** [https://aladin.cds.unistra.fr/AladinLite/](https://aladin.cds.unistra.fr/AladinLite/)
- **Harvard/CDS SIMBAD TAP Service:** [https://simbad.harvard.edu/simbad/sim-tap/sync](https://simbad.harvard.edu/simbad/sim-tap/sync)
