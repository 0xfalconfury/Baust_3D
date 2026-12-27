# 🏛️ BAUST Saidpur — Interactive 3D Campus Visualization

An interactive, browser-based 3D digital representation of **Bangladesh Army University of Science and Technology (BAUST), Saidpur**, developed using **Three.js**.

Explore the university campus through an immersive 3D environment featuring detailed academic and administrative buildings, student residential halls, campus roads, landscaped areas, landmarks, animated vehicles, dynamic weather, and interactive camera controls.

<p align="center">
  <a href="https://baust-saidpur.vercel.app/">
    <strong>🌐 Explore the Live 3D Campus</strong>
  </a>
</p>

---

## 🌐 Live Demo

- **Project Website:** [https://baust-saidpur.vercel.app/](https://baust-saidpur.vercel.app/)
- **Campus Location:** Saidpur, Nilphamari, Bangladesh
- **Geographical Coordinates:** `25.7624585° N, 88.9178923° E`
- **Google Maps:** [View Campus on Google Maps](https://www.google.com/maps?q=25.762458501215804,88.91789229743009)

---

## 📸 Project Overview

This project recreates the BAUST Saidpur campus as an interactive 3D environment using Three.js and procedural graphics.

The visualization is designed around campus reference photographs and the updated campus layout map (`Full map update.jpg`), with attention to building placement, architectural appearance, surrounding infrastructure, and landscape details.

Unlike a conventional static campus map, this application allows visitors to freely explore the environment, switch between predefined camera perspectives, experience different times of day and seasons, and observe animated campus elements.

### Key Highlights

- Interactive 3D campus environment
- Map-inspired campus layout and building placement
- Detailed architectural structures and campus landmarks
- Animated campus transportation
- Dynamic lighting and environmental conditions
- Procedurally generated textures and signage
- Interactive camera presets and floating location labels
- Single-file application architecture with no build process

---

## ✨ Features

### 1. Interactive 3D Environment

- Fully navigable 3D campus built with Three.js
- Smooth camera movement and transitions
- Realistic lighting, shadows, and environmental fog
- Detailed campus roads, walkways, gardens, and open spaces
- Orbit-based camera controls for exploration

### 2. Multiple Camera Presets

Explore important campus locations through predefined camera perspectives:

- Front View
- Drone View
- Top View
- Admin Path
- Academic Stairs
- Central Atrium
- Classrooms
- Shaheed Minar
- Medical Center & Gate 2
- Cafe & Research Center
- Abbas Uddin Hall
- Taramon Bibi Hall
- Reset View

### 3. Dynamic Time and Weather System

Experience the campus under different environmental conditions.

#### Time of Day

- 🌅 Morning
- ☀️ Day
- 🌇 Golden Hour
- 🌙 Night

#### Season and Weather

- 🌿 Summer
- 🌧️ Monsoon
- 🍂 Autumn
- ❄️ Winter

#### Environmental Effects

- Dynamic sunlight and ambient lighting
- Nighttime garden lamp illumination
- Animated falling rain during monsoon
- Dense atmospheric fog during winter
- Weather-responsive sky and environmental colors
- Drifting high-texture volumetric cumulus clouds

Time and seasonal settings can be combined independently.

### 4. Animated Campus Transportation

The campus environment includes animated vehicles traveling along the main road:

- Sedans with headlights, taillights, and alloy wheels
- Green-and-white BAUST campus buses
- Bangladeshi CNG auto-rickshaws
- Continuously animated vehicle movement

A waving Bangladesh national flag adds further realism to the campus environment.

### 5. Procedural Texture Generation

All major surface textures and visual elements are generated programmatically using the HTML Canvas API, eliminating the need for an external image-texture server.

| Texture | Description |
| :--- | :--- |
| `texGrass` | Organic grass with mowing patterns |
| `texAsphalt` | Weathered road surface |
| `texSidewalk` | Concrete sidewalk texture with expansion joints |
| `texDirtRoad` | Earthy gravel and soil |
| `texCorrugatedRoof` | Corrugated metal roofing |
| `texOpenPlaceTiles` | Sandstone and terracotta courtyard tiles |
| `texRedPaver` | Red-brick paving |
| `texBrick` | Terracotta brickwork |
| `texAlpana` | Traditional floral Alpana walkway |

Additional procedural graphics include Bangla and English signboards, BAUST banners, institutional emblems, and Shaheed Minar inscriptions.

### 6. Interactive Campus Labels

Floating 3D-projected labels identify major campus locations:

- Building names and landmarks
- Campus gates and entrances
- Roads and important pathways
- Major campus facilities

Labels can be enabled or disabled using the interface.

---

## 🏗️ Campus Areas and Infrastructure

The 3D environment represents the major facilities and surrounding infrastructure of both the North and South Campus.

### North Campus

| Building / Area | Features |
| :--- | :--- |
| **Academic Building** | Six-story courtyard complex, entrance portico, balconies with railings, classroom doors, rooftop structures, and institutional signage. |
| **Administrative Building** | Courtyard architecture, landscaped interior, teal corrugated roofs, and administrative entrance canopy. |
| **Open Place** | Tiled open plaza extending to Shaheed Minar, landscaped surroundings, benches, and garden lighting. |
| **Shaheed Minar** | Memorial structure with stepped platform, marble inscription slabs, and decorative pillars. |
| **Open Field** | Landscaped grass field with a waving Bangladesh national flag. |
| **Main Gate** | Brick-pillared entrance with perimeter fencing and internal driveway. |
| **Second Gate** | Additional campus entrance and surrounding infrastructure. |
| **Medical Center** | Peach-colored medical facility, ambulance parking, covered shed, and gazebo. |
| **Pubali Bank ATM** | Dedicated glass-fronted ATM booth flush with the road boundary. |
| **Trust Bank ATM** | Separate glass-fronted ATM booth flush with the road boundary. |
| **Bike & Cycle Parking** | Covered parking shed with multiple parked bikes and cycles. |
| **North Boundary** | Perimeter wall, rear pond, palm trees, and overhead water tower. |

### South Campus

| Building / Area | Features |
| :--- | :--- |
| **Abbas Uddin Hall** | Five-story boys' residential hall with peach-and-white exterior and boundary wall. |
| **Taramon Bibi Hall** | Five-story girls' residential hall with cream-and-white exterior and boundary wall. |
| **Mechatronics Club** | Dedicated enclosed compound with access gates. |
| **CAFE** | Separate campus facility within the club and research compound. |
| **Research Center** | Dedicated research facility with surrounding infrastructure. |
| **Research Parking** | Paved parking area, marked parking bays, covered shed, big tree, and parked vehicles. |
| **Random Building** | Three-story annex-style building beside the proper west road. |
| **West Dirt Road** | Earth-textured access road beside Mechatronics Club. |
| **East Dirt Road** | Road separating the research parking area and Taramon Bibi Hall. |
| **Neighborhood** | Surrounding residential houses, trees, and environmental structures. |

---

## 🛠️ Technology Stack

The project uses lightweight web technologies and the Three.js rendering engine.

| Technology | Purpose |
| :--- | :--- |
| **HTML5** | Application structure |
| **CSS3** | Interface design and styling |
| **JavaScript (ES5-compatible)** | 3D logic, animations, and interactions |
| **Three.js r128** | 3D rendering and scene management |
| **OrbitControls** | Interactive camera navigation |
| **Canvas API** | Procedural texture generation |
| **WebGL** | Hardware-accelerated 3D rendering |
| **Vercel** | Deployment and web hosting |

### Three.js Dependencies

```html
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
```

---

## 🚀 Getting Started

The application uses a single-file architecture and does not require a package manager, bundler, or build process.

### Prerequisites

- A modern web browser (Chrome, Edge, Firefox, or Safari)
- An active internet connection to load Three.js from the CDN

### Run Locally

1. **Clone the repository:**

   ```bash
   git clone <YOUR_GITHUB_REPOSITORY_URL>
   ```

2. **Navigate to the project directory:**

   ```bash
   cd <YOUR_PROJECT_FOLDER>
   ```

3. **Start a local development server (optional):**

   Using Python:

   ```bash
   python -m http.server 8000
   ```

4. **Open the application:**

   Visit:

   ```text
   http://localhost:8000/index.html
   ```

   Alternatively, open `index.html` directly in a modern browser.

---

## 🎮 User Controls

| Action | Desktop | Touch Devices |
| :--- | :--- | :--- |
| **Rotate Camera** | Left-click + Drag | One-finger Drag |
| **Pan Camera** | Right-click + Drag | Two-finger Drag |
| **Zoom In / Out** | Mouse Wheel | Pinch Gesture |
| **Change Camera View** | Bottom Navigation Bar | Tap View Button |
| **Change Time** | Top-right Time Control | Tap Time Control |
| **Change Season** | Top-right Season Control | Tap Season Control |
| **Auto-Rotate** | Auto-Rotate Button | Tap Button |
| **Toggle Labels** | Labels Button | Tap Button |

---

## 📁 Project Structure

```text
BAUST-Saidpur/
│
├── index.html              # Main interactive 3D application
├── index copy.html         # Backup application file
├── README.md               # Project documentation
│
├── Full map update.jpg     # Updated campus reference map
├── *.jpg                   # Campus reference photographs
└── *.jpeg                  # Additional reference photographs
```

The main application is contained entirely within `index.html`, including:

- HTML structure
- CSS styling
- Three.js scene initialization
- Procedural texture generation
- Campus building geometry
- Vehicle and environmental animations
- Camera presets
- Interactive user interface

---

## ⚙️ Customization and Development

The JavaScript code inside `index.html` is organized into numbered sections to make editing and maintenance easier.

| Section | Functionality |
| :--- | :--- |
| `1–2` | Scene setup, camera, renderer, fog, and lighting |
| `3` | Procedural texture generation |
| `4` | Reusable geometry and object creation helpers |
| `5–6` | Ground, roads, fences, gates, and boundary walls |
| `7–15` | Campus buildings, plazas, halls, parking, and surroundings |
| `16` | Floating campus labels |
| `17` | Camera presets |
| `18` | Time-of-day and seasonal systems |
| `19–20` | Window resizing, clouds, and animation loop |

### Common Customizations

- **Rename a campus label:** Edit the corresponding object inside the `labelsData` array.
- **Change camera positions:** Modify the `pos` and `target` vectors inside the `presets` object.
- **Adjust cloud density:** Modify the cloud generation loop inside `buildVolumetricClouds()`.
- **Customize ground textures:** Edit the procedural texture generation functions and their color values in Section 3.
- **Add vehicles:**

  ```javascript
  spawnRoadCar(x, z, dir, hexColor);
  spawnCampusBus(x, z, dir);
  spawnAutoRickshaw(x, z, dir);
  ```

---

## ⚡ Performance Optimization

For improved performance on lower-end devices, consider:

- Reducing the rain particle count (`rainCount`)
- Reducing the number of cloud clusters
- Lowering shadow map resolution
- Limiting unnecessary geometry complexity
- Reducing rendering effects on mobile devices

### Default Environmental Settings

| Parameter | Default Value |
| :--- | :--- |
| **Rain Particles** | `1,600` |
| **Cloud Clusters** | `18` |
| **Shadow Map Resolution** | `2,048 × 2,048` |
| **Three.js Version** | `r128` |

---

## 🗺️ Reference Materials

The campus model was developed with reference to:

- Updated BAUST campus layout map (`Full map update.jpg`)
- Campus building photographs
- Architectural and environmental reference images
- Campus roads, pathways, and infrastructure references
- Geographical coordinates of BAUST Saidpur

### Coordinate Reference

```text
Latitude:  25.762458501215804
Longitude: 88.91789229743009
```

[Open Location in Google Maps](https://www.google.com/maps?q=25.762458501215804,88.91789229743009)

---

## 🌍 Deployment

The project is deployed using **Vercel**:

- **Live Application:** [https://baust-saidpur.vercel.app/](https://baust-saidpur.vercel.app/)

Since the project does not require a build step, deployment can be performed by connecting the GitHub repository to Vercel and deploying the static `index.html` application.

---

## 🔧 Troubleshooting

### Blank screen
- Verify your internet connection.
- Ensure the Three.js CDN scripts load successfully.
- Open browser Developer Tools (`F12`) and check the Console for JavaScript errors.

### Low frame rate
- Reduce `rainCount` or the number of cloud clusters.
- Lower the shadow map resolution.
- Close unnecessary browser tabs.

### Camera controls are not working
- Ensure `OrbitControls` has loaded successfully.
- Check for JavaScript errors in the browser console.
- Try an updated version of Chrome, Edge, Firefox, or Safari.

---

## 🎯 Project Objectives

This project was developed to:

- Create an interactive digital representation of BAUST Saidpur
- Present the university's campus layout in an immersive 3D environment
- Improve accessibility to campus landmarks and facilities through virtual exploration
- Demonstrate the capabilities of Three.js and procedural 3D graphics
- Explore browser-based 3D visualization without requiring complex build tools

---

## 👨‍💻 Author & Credits

- **Project:** BAUST Saidpur — Interactive 3D Campus Visualization
- **Institution:** Bangladesh Army University of Science and Technology (BAUST), Saidpur
- **Location:** Saidpur, Nilphamari, Bangladesh
- **Live Demo:** [https://baust-saidpur.vercel.app/](https://baust-saidpur.vercel.app/)

> **Disclaimer:** This is a visual 3D reconstruction created from available campus photographs and layout references. It is not an official architectural or engineering CAD model.

---

## 📜 License

Specify your preferred open-source license before publishing or redistributing this project. If you intend to make the project publicly reusable, consider the **MIT License**, provided you have the necessary rights to distribute all included reference images and assets.

---

<p align="center">
  <strong>BAUST Saidpur — Bringing the Campus to Life in 3D.</strong><br>
  Explore. Discover. Experience.<br><br>
  🌐 <a href="https://baust-saidpur.vercel.app/">Visit the Interactive 3D Campus</a>
</p>
