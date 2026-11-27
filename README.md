# 🏆 Gimnazija „Bora Stanković“ — 3D Urban Micro-Intervention (KreNI12 1st Place)

> **KreNI12 – Co-Design Champions (1st Place)**
> Our team — **Maša Stojanović, Vuk Jovanović, Teodora Stanković, Nađa, and Denizhan Şahin** — won **1st place** with this project for **Gimnazija „Bora Stanković“** at the **KreNI12 Co-Design Workshop** held at **Science and Technology Park Niš**.
>
> 📸 **[View the official Instagram post](https://www.instagram.com/p/DgPydyxi_Gd/)**

![KreNI12 Co-Design Champions](./assets/kreni-team.jpg)

---

## Overview

An interactive, zero-build-step **3D Before / After (`PRE / POSLE`)** web visualization built with **Three.js** and **OrbitControls** that transforms an underused grassy backyard at **Gimnazija „Bora Stanković“ (Niš, Serbia)** into a durable, sustainable, youth-friendly outdoor sports and socializing hub within a **€2,000 budget** and **30-day implementation plan**.

### Srpski (SRB)
Interaktivna **3D Pre / Posle (`PRE / POSLE`)** web vizualizacija koja neiskorišćeno dvorište **Gimnazije „Bora Stanković“ u Nišu** pretvara u održiv, funkcionalan prostor za sport i druženje učenika u okviru budžeta od **2.000 €** i roka realizacije od **30 dana**.

---

## Key 3D & Interactive Features

- **One-Click `PRE / POSLE` Animated Toggle (`Space`)**: Compare the existing empty backyard against the completed micro-intervention with smooth staggered animations.
- **Full Architectural & Landscape Micro-Intervention**:
  - **Concrete Ping-Pong Table + Curbed Gravel Pad (`5.2m × 3.8m`)**: Vandal-resistant concrete table with perforated metal net, rallying ball, and permeable compacted gravel framed by concrete curbs (`ivičnjaci`).
  - **2-Tier Euro-Pallet Tribune (`4–5 students`)**: Upcycled slatted Euro-pallets with woven outdoor cushions and throw pillows.
  - **12 m² Greenery Zone**: Wooden planter crates with native flowers, herb pots, ornamental grasses, and natural river-stone borders.
  - **Rainwater Harvesting Barrel (`KIŠNICA`)**: 200L rain barrel connected to the school downspout (`oluk`) for zero-tap-water irrigation.
  - **Circular Wooden Tree Bench, Curved Gravel Walkway & Stepping-Stone Path**: Additional landscape integration alongside the historic neo-classical school facade.
  - **6 Animated High-School Students** (`👥 Učenici / Students` toggle): 2 playing ping-pong, 2 chatting on the pallet tribune, 1 relaxing on the circular tree bench, and 1 spectating.
- **Day / Golden-Hour Dusk Lighting (`T`)**: Switch between natural daylight and twilight to showcase solar pathway bollards, brick-wall architectural downlights, park lamp posts, and warm school windows.
- **6 Camera Presets (`1`–`6`)**: `Overview`, `Ping-Pong Zone`, `Pallet Tribune`, `Tree Bench & Path`, `Rainwater & 12m²`, and `Top-Down Plan` (with automatic 2D architectural dimension overlays).
- **Interactive 3D Budget Hotspots (`H`) & Collapsible Jury Drawer**: Itemized €2,000 budget, 30-day timeline, and alignment with all 5 jury criteria.
- **Instant Bilingual UI (`SRB / ENG`, `L`)** + **KreNI12 Champions Welcome Popup**.

---

## Budget Breakdown (Total: 2.000 €)

| Item | Description | Estimated Cost |
| :--- | :--- | :---: |
| **Ping-Pong Table & Gravel Pad** | Fixed concrete ping-pong table, concrete curbs (`ivičnjaci`), compacted gravel (`šljunak`) | ~1.200 € |
| **Euro-Pallet Tribune** | Upcycled Euro-pallets, eco wood protectant, outdoor cushions for 4–5 students | ~220 € |
| **12 m² Greenery & Rain Barrel** | Native plants, soil, wooden planter crates, natural stones, `KIŠNICA` rain barrel | ~250 € |
| **Logistics & Hardware** | Transport, fasteners, hand tools, and contingency *(volunteer labor by students = €0)* | ~330 € |
| **Total** | **Student Parliament & Eco-Club long-term care** | **2.000 €** |

---

## 30-Day Implementation Plan

1. **Week 1 — Prep & Procurement**: Site measurement, ground clearing, sourcing concrete table, curbs, gravel, and Euro-pallets.
2. **Week 2 — Groundwork & Table**: Laying concrete curbs, compacting the `5.2m × 3.8m` gravel pad, and anchoring the concrete table.
3. **Week 3 — Student Pallet Workshop**: Students sand, treat, and assemble the 2-tier Euro-pallet tribune and fit outdoor cushions.
4. **Week 4 — Greenery & Launch**: Planting the `12 m²` greenery zone, connecting the `KIŠNICA` rain barrel to the downspout, and opening the space.

---

## Project Structure

```text
projetct_kreni/
├── index.html             # Self-contained Three.js 3D web app (no build step)
├── README.md              # Project documentation
└── assets/
    ├── kreni-team.jpg     # KreNI12 1st Place team photo with trophy
    └── kreni-award.jpg    # KreNI12 award ceremony photo
```

---

## Running Locally

No installation or build step is required. Start a local static server from the project folder:

```bash
python3 -m http.server 8765
```

Then open **http://localhost:8765** in your browser. *(An internet connection is required to load Three.js and Google Fonts via CDN.)*

### Keyboard Shortcuts

| Key | Action |
| :---: | :--- |
| `Space` | Toggle **PRE / POSLE** |
| `1` – `6` | Switch camera presets (`6` = Top-Down Architectural Plan) |
| `T` | Toggle **Day / Dusk** (`☀️ Dan / 🌇 Sumrak`) lighting |
| `H` | Show / hide 3D budget hotspots |
| `L` | Switch language (**SRB / ENG**) |
| `Esc` | Close active popup or detail card |

---

## Deploying to Cloudflare Pages

Deploy the entire folder (`index.html` + `assets/`) via **Cloudflare Dashboard → Workers & Pages → Create → Pages → Upload assets**, or via Wrangler CLI:

```bash
npx wrangler pages deploy . --project-name=bora-stankovic-3d
```
