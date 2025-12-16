# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the **Environmental Trends Tracker (ETT)** - a Vue.js 2 application for visualizing and exploring environmental data related to coastal habitats and water quality in Massachusetts embayments. The application provides interactive maps, charts, and data visualizations for habitat monitoring (eelgrass, salt marsh, tidal flats, diadromous fish) and water quality metrics (nitrogen, dissolved oxygen, pH, etc.).

## Development Commands

```bash
# Install dependencies
npm install

# Run development server with hot-reload
npm run serve

# Build for production
npm run build

# Lint and fix files
npm run lint
```

## Data Requirements

**CRITICAL**: This application is data-driven and **requires static data files to function**. The app loads environmental monitoring data at runtime via `fetch()` calls.

### Data Location

All data files must be located in `public/data/` during development, or `dist/data/` in the built application. The directory structure must be:

```
public/data/
├── embayments_wgs.geojson              # Embayment boundaries
├── habitat_goals_percents.json         # Habitat restoration goals
├── habitat_legend_years.json           # Year metadata for habitat periods
├── habitat_quantities.json             # Habitat area measurements
├── stations.json                       # Water quality monitoring stations (GeoJSON)
├── eelgrass_current_wgs.geojson       # Current eelgrass extent
├── eelgrass_historic_wgs.geojson      # Historic eelgrass extent
├── salt_marsh_current_wgs.geojson     # Current salt marsh extent
├── salt_marsh_historic_wgs.geojson    # Historic salt marsh extent
├── tidal_flats_current_wgs.geojson    # Current tidal flats extent
├── tidal_flats_historic_wgs.geojson   # Historic tidal flats extent
├── diadromous_fish_current_wgs.geojson # Current diadromous fish habitat
├── df_migratory_buffer_wgs.geojson    # Diadromous fish migratory corridors
├── df_spawning_current_wgs.geojson    # Diadromous fish spawning areas
└── wq/                                 # Water quality time series data
    ├── {station1}.json                 # One file per station (~1,044 files)
    ├── {station2}.json
    └── ...
```

### Data Loading Pattern

All data is loaded at **runtime** (not build time) via `fetch()` calls:

- **Map layers**: Loaded in `MapView.vue` when component mounts or user toggles layers
- **Habitat graphs**: Loaded in graph components (`HabitatGraph.vue`, etc.) when user selects embayment
- **Water quality graphs**: Loaded in `WaterQualityGraph.vue`/`WaterQualityGraphLarge.vue` when user selects station
- **Station metadata**: Loaded once in `MapView.vue` to render monitoring station points

### Build-time vs Runtime

Since data is loaded via runtime `fetch()` calls (not ES module imports), data files:
- **Do NOT need to be present during `npm run build`**
- **MUST be present when the app is served** (either in `public/` for dev or `dist/` for production)
- Can be added to `dist/` folder after building
- Are approximately **70MB uncompressed** (~1,050 files total)

### Data Format Examples

**Water quality station data** (`wq/{station}.json`):
```json
[
  {
    "param": "DO",
    "units": "mg/L",
    "values": [{"datetime": "2004-08-02T00:00:00-0400", "value": 6.45}]
  },
  {
    "param": "PH",
    "units": "std units",
    "values": [{"datetime": "2004-08-02T00:00:00-0400", "value": 7.2}]
  }
]
```

**Habitat legend years** (`habitat_legend_years.json`):
```json
[
  {"HABITAT": "eelgrass", "PERIOD": "current", "YEAR": "2015-2017"},
  {"HABITAT": "eelgrass", "PERIOD": "historic", "YEAR": "1995"}
]
```

## Tech Stack

- **Framework**: Vue.js 2.6.14
- **State Management**: Vuex 3.6.2
- **Routing**: Vue Router 3.5.3
- **UI Framework**: Bootstrap Vue 2.21.2
- **Mapping**: Leaflet 1.7.1 with vue2-leaflet
- **Charts**: Highcharts 10.0.0 with highcharts-vue
- **Build Tool**: Vue CLI 5.0

## Architecture

### Application Structure

The app has a simple two-view structure:
- `/` - **IntroView**: Landing/introduction page
- `/explorer` - **ExplorerView**: Main interactive explorer with map and data visualizations

### Component Organization

**Main Layout Components** (in `src/components/`):
- `HeaderContainer.vue` - Top navigation/header
- `MarginLeft.vue` - Left sidebar controls
- `MarginRight.vue` - Right sidebar for data display and graphs
- `MarginInstructions.vue` - Quick start instructions (shown initially)
- `MapView.vue` - Main Leaflet map component (27KB, contains core map logic)
- `ModalStart.vue` - Initial welcome modal

**Sub-components** (in `src/components/subs/`):
- Graph components: `HabitatGraph.vue`, `HabitatGraphDynamic.vue`, `WaterQualityGraph.vue`, `WaterQualityGraphLarge.vue`, `DiadromousFishGraph.vue`
- Graph headers: `HabitatGraphHeader.vue`, `WaterQualityGraphHeader.vue`
- Map-related: `MapLegend.vue`, `StationTooltip.vue`, `MetricIndexToggle.vue`
- Learn/info modals: `LearnHabitat.vue`, `LearnWaterQuality.vue`, `LearnHabitatGoals.vue`, `LearnDataSources.vue`

### State Management (Vuex Store)

The Vuex store (`src/store.js`) manages all application state with a flat structure. Key state categories:

**Selected Data**:
- `habitat` - Current habitat type ('eelgrass', 'salt marsh', 'tidal flats', 'diadromous fish')
- `waterQuality` - Current water quality metric ('nitrogen', 'dissolved oxygen', 'pH', etc.)
- `habitatGraphVariable` / `waterQualityGraphVariable` - Variables for graphing
- `habitatIndex` - Habitat index selection

**Map Layers** (boolean toggles):
- `baseLayer` - Base map layer toggle
- `pointsLayer` - Water quality monitoring stations
- `metricLayer` - Metric overlay layer
- `habitatIndexLayer` - Habitat index layer

**Selected Locations**:
- `embayment` - Selected embayment for habitat data
- `station` - Selected water quality monitoring station
- `stationEmbayment` - Embayment associated with selected station

**UI State**:
- `showQuickStart` - Show/hide quick start instructions
- `showModalStart` - Show/hide welcome modal
- `showLargeGraph` / `showHabitatGraphDynamic` / `showDiadromousFishGraphDynamic` - Graph visibility toggles
- `plotHabitatGraph` / `plotWaterQualityGraph` - Graph plotting state
- `resetZoom` - Map zoom reset trigger

**Data**:
- `habitatGraphData` - Cached habitat graph data
- `legendYears` - Year information for habitat legends (historic/current for each habitat type)
- `dfLegendColor` - Diadromous fish legend color state

### Constants and Configuration

`src/lib/constants.js` (29KB) contains all configuration data:
- `waterQualitySelections` - Available water quality metrics
- `habitatSelections` - Available habitat types
- `waterQualityThresholds` - Threshold values, units, scales for each water quality metric
- `imageLibraryHabitat` / `imageLibraryWaterQuality` - Image assets, colors, and explanatory text for each metric/habitat
- Map styling and data visualization configurations

When working with metrics, thresholds, or display text, check `constants.js` first - it's the single source of truth for all environmental data configurations.

### Data Flow Patterns

1. **User selects habitat/water quality metric** → Vuex action → State mutation → Components react to state changes
2. **Map interactions** (click embayment/station) → `MapView.vue` dispatches Vuex actions → State updates → Sidebar components show relevant graphs
3. **Layer toggles** → Boolean state mutations → `MapView.vue` shows/hides Leaflet layers
4. **Graph rendering** → Components watch relevant Vuex state → Fetch data if needed → Render with Highcharts

### Asset Organization

- `src/assets/icons/` - SVG icons for habitats and UI elements
- `src/assets/imgs/` - Photos and imagery for habitats and water quality
- `src/assets/logos/` - Organization logos
- `src/assets/styles.css` - Global styles

## Key Implementation Notes

1. **Vuex Actions Pattern**: The store uses simple action → mutation pattern. Actions are thin wrappers around mutations (e.g., `setHabitat` action calls `SET_HABITAT` mutation). Mutations handle all state changes.

2. **Component Communication**: Components communicate exclusively through Vuex store - no props drilling or event bubbling for application state.

3. **Map Component**: `MapView.vue` is the largest and most complex component. It manages all Leaflet map interactions, layer rendering, and map-related state synchronization.

4. **Graph Components**: Multiple graph component variants exist for different contexts (dynamic vs. static, large vs. inline). They all use Highcharts but with different configurations.

5. **Bootstrap Vue**: UI components heavily use Bootstrap Vue components (`b-button`, `b-modal`, `b-form-select`, etc.) rather than plain HTML elements.

6. **Constants Usage**: Always import constants from `src/lib/constants.js` rather than hardcoding values. This includes colors, threshold values, metric names, and all display configurations.
