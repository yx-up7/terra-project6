# 🌍 Terra — The Thermal Story of Earth

**Terra** is an interactive 3D web platform that visualizes land surface temperature data from NASA's Terra satellite. Through a rotating 3D globe and time-based heatmap visualizations, users can explore Earth's thermal patterns across different periods and compare them with a historical baseline.

Developed as part of the **NASA Space Apps Challenge — "Animation Celebration of Terra Data!"**, Terra transforms scientific data into an accessible visual experience that encourages environmental awareness through interactive storytelling.

<p align="center">
  <img src="temp_map_2024-01.png" alt="Terra temperature visualization" width="80%">
</p>

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [NASA Space Apps Challenge](#-nasa-space-apps-challenge)
- [Key Features](#-key-features)
- [NASA Data](#-nasa-data--processing)
- [Data Comparison](#-data-comparison)
- [Technologies Used](#-technologies-used)
- [Project Components](#-project-components)
- [How to Use](#-how-to-use)
- [Team Members](#-team-members)
- [Future Improvements](#-future-improvements)
- [Presentation](#-presentation)

## 🌎 Project Overview

Terra aims to make Earth observation data easier to explore and understand.

The platform uses a 3D interactive globe to present land surface temperature patterns derived from NASA's Terra satellite data. Users can select available years and months, view the corresponding thermal visualization, and explore differences against a historical reference period.

The project also explores environmental education through a companion game currently under development, where players navigate polluted environments, collect trees, and plant them to communicate the importance of environmental restoration.

## 🛰️ NASA Space Apps Challenge

Terra was created in response to the NASA Space Apps Challenge titled **"Animation Celebration of Terra Data!"**, which celebrates the 25th anniversary of NASA's Terra satellite.

The challenge encourages participants to use Terra's scientific datasets to create animated or interactive products that communicate Earth science stories and their impact on people, communities, and the environment.

Our project addresses this challenge by:

- Visualizing land surface temperature data from Terra's MODIS instrument.
- Presenting thermal patterns through an interactive 3D globe.
- Allowing users to explore different time periods.
- Comparing selected data with a historical reference.
- Communicating environmental topics through visual storytelling.

## ✨ Key Features

### 🌐 Interactive 3D Globe

- Explore Earth through a 3D globe.
- Rotate and zoom to inspect the planet.
- Display temperature-related visualizations on the globe.

### 📅 Time-Based Exploration

- Select a year and month from the available options.
- Submit the selected period to display its visualization.
- Explore the available historical and recent datasets.

### 🌡️ Temperature Visualization

- Display global land surface temperature patterns.
- Use color-based heatmaps to distinguish warmer and cooler regions.
- Present scientific information in an accessible visual format.

### 📊 Historical Comparison

- Compare a selected period with the February 2000 reference dataset.
- Explore the visual differences between the historical reference and the selected period.

### 🎮 Educational Game — In Development

A companion educational game is being developed separately.

Its concept includes:

- Navigating through a polluted environment.
- Avoiding obstacles and harmful elements.
- Collecting trees throughout the level.
- Planting collected trees at the end of each level.

The game is currently a separate development component and is not integrated into the public web platform.

## 🛰️ NASA Data & Processing

Terra uses the **MOD11C2** dataset from NASA's Terra satellite, collected by the MODIS (Moderate Resolution Imaging Spectroradiometer) instrument.

MOD11C2 provides global 8-day composites of **Land Surface Temperature (LST)** and emissivity.

| Property | Description |
|---|---|
| Satellite | NASA Terra |
| Instrument | MODIS |
| Dataset | MOD11C2 |
| Product | Land Surface Temperature / Emissivity 8-Day L3 Global 0.05° CMG |
| Temporal Coverage | February 2000 – Present |
| Temporal Resolution | 8-day composites |
| Spatial Resolution | 0.05° (approximately 5.6 km) |
| Original Format | HDF |
| Visualization Data | JSON |

### Data Processing Workflow

The project uses processed temperature data to generate visualizations for the web platform.

The broader project also includes a separate Python-based analytical component intended to:

1. Read MOD11C2 HDF files.
2. Extract and filter land surface temperature values.
3. Prepare structured data.
4. Export processed results in JSON format.

**Note:** The Python analytical component is separate from the public website. The current web visualization uses preprocessed data rather than automatically receiving datasets from the analytical server.

> **Scientific note:** MOD11C2 represents land surface temperature, not air temperature. The visualization should therefore be interpreted as surface temperature patterns, not direct measurements of atmospheric temperature.

## 📊 Data Comparison

One of Terra's visualization features presents a comparison between a selected period and a historical reference from February 2000.

The repository includes sample temperature map files for the historical reference and multiple months from 2024 and 2025.

### Historical Reference — February 2000

<p align="center">
  <img src="temp_map_2000-02.png" alt="February 2000 reference temperature map" width="80%">
</p>

### Example — 2024

<p align="center">
  <img src="temp_map_2024-01.png" alt="January 2024 temperature map" width="80%">
</p>

### Example — 2025

<p align="center">
  <img src="temp_map_2025-09.png" alt="September 2025 temperature map" width="80%">
</p>

These images are examples of the datasets included in the repository, not a complete representation of every available date.

## 🛠️ Technologies Used

### Web Development
- **HTML5** — Web page structure.
- **CSS3** — Styling and visual presentation.
- **JavaScript** — Application logic and interactivity.
- **Three.js** — 3D globe rendering and visualization.
- **GitHub Pages** — Web hosting.

### Data Analysis
- **Python** — Separate analytical data-processing component.
- **HDF** — Original scientific dataset format.
- **JSON** — Structured data for visualization.

### 3D Modeling & Animation
- **Blender** — 3D assets and animations for project storytelling and presentation.

### Game Development
- **Unity** — Educational game development.
- **C#** — Game logic and interactions.

## 🧩 Project Components

Terra brings together several components developed for different purposes:

| Component | Purpose | Status |
|---|---|---|
| Web Visualization | Interactive globe and temperature exploration | Available in repository |
| Data Processing | HDF parsing and JSON preparation | Separate component |
| 3D Assets & Animation | Visual assets and storytelling | Supporting component |
| Educational Game | Environmental awareness through gameplay | In Development |

The analytical server and educational game are not automatically integrated into the current web application.

## 🚀 How to Use

### Web Visualization

The repository contains the web application files.

To explore the project locally:

1. Clone the repository:

   ```bash
   git clone https://github.com/yx-up/terra-project6.git
   ```

2. Navigate to the project directory:

   ```bash
   cd terra-project6
   ```

3. Open `index.html` in a modern web browser.

The project uses its bundled frontend assets and preprocessed data files.

### Exploring the Visualization

1. Open the Terra web page.
2. Select an available year.
3. Select a month.
4. Click **Submit**.
5. Explore the resulting visualization using the interactive globe.
6. Inspect the comparison with the February 2000 reference.

> The currently available data and time selections depend on the datasets included in the repository. Real-time NASA data ingestion is not part of the current web application.

## 👥 Team Members

Terra was developed through a collaborative effort combining web development, data analysis, game development, animation, and visual design.

| Team Member | Contribution |
|---|---|
| Omar Abu Jarboush | Data analysis and backend logic |
| Yanal Abed | Web development and interface integration |
| Saif Kharashqa | Game development and Unity |
| Osama Abu Awad | Animation and Blender assets |
| Mohammed Hanandeh | Presentation and media coordination |
| Basel Rashdan | Graphic design and visual identity |

## 🔮 Future Improvements

- Connect the analytical server with the web visualization.
- Automate the processing and integration of new NASA datasets.
- Expand the available historical data.
- Improve the scientific interpretation of temperature comparisons.
- Complete the educational game.
- Integrate the game into the Terra platform.
- Add more interactive data layers and educational content.

## 📚 Presentation

Explore the project presentation:

[View Terra Presentation Slides](https://drive.google.com/file/d/1qynu3EI18X5k18qKDNXbsiAOhwQ-wWmm/view?usp=sharing)

## 🌱 Final Thoughts

Terra explores how scientific data can become an engaging and accessible experience.

By combining NASA Earth observation data, interactive 3D visualization, and environmental storytelling, the project aims to help people better understand the planet and the environmental changes shaping it.

**Explore the data. Understand the planet. Inspire change.**

---

*Developed as part of the NASA Space Apps Challenge.*
