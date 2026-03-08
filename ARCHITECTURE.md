Architecture: Canopy Change & Risk Mini‑Pipeline
1. Overview
This project implements a small end‑to‑end pipeline that takes satellite imagery over a forested area at two dates, computes vegetation health using NDVI, detects canopy change, and assigns a simple risk rating to each project polygon. NDVI (Normalized Difference Vegetation Index) is a standard remote‑sensing metric that uses red and near‑infrared reflectance to quantify vegetation vigor, with values from −1 to 1 where higher values indicate healthier vegetation.

The system is intentionally simplified to resemble part of what a company like Sylvera does: satellite data ingestion, geospatial analysis, a small model/heuristic on top, and a web interface for interpreting the results.

2. High‑level flow
Load satellite imagery (two dates) and extract the red and NIR bands.

Compute NDVI for each date.

Define a handful of “project” polygons (AOIs) within the scene.

For each AOI, compute NDVI summary metrics at each date.

Compute NDVI change (delta NDVI) between dates and aggregate per AOI.

Apply a simple rule‑based / clustering “risk model” to assign Low/Medium/High canopy‑loss risk per AOI.

Expose results via a minimal FastAPI backend and a Leaflet/React‑Leaflet web map.

3. Tech stack
Language: Python 3.x

Core geospatial:

rasterio – raster IO and NDVI computation.

geopandas – vector AOI handling (GeoJSON polygons).

shapely – geometry operations.

Numerical: numpy for array math.

API: FastAPI with pydantic models.

Frontend: React + Leaflet (or React‑Leaflet) for map visualization.

Testing: pytest for unit tests.

4. Data model
4.1 Raster data
Input: two raster files (e.g. Sentinel‑2/Landsat tiles) with at least red and NIR bands for dates t0 and t1.

Internal representation:

RasterMeta

path: str

date: datetime

crs: rasterio.crs.CRS

transform: affine.Affine

red_band_index: int

nir_band_index: int

4.2 AOI / project polygons
Stored as GeoJSON.

Each AOI:

id: str

name: str

geometry: GeoJSON Polygon/MultiPolygon

crs: str (e.g. EPSG:4326)

4.3 Metrics per AOI and date
For each (aoi_id, date):

mean_ndvi: float

std_ndvi: float

ndvi_histogram_bins: list[float]

ndvi_histogram_counts: list[int]

4.4 Change and risk
For each aoi_id:

mean_delta_ndvi: float

delta_ndvi_p10: float (10th percentile)

degraded_fraction: float (fraction of pixels below a delta threshold if using pixel‑level classification)

risk_score: float (0–1)

risk_level: str ("low" | "medium" | "high")

5. Module layout
src/
  ingest.py        # Load rasters and AOIs
  ndvi.py          # NDVI and delta NDVI calculations
  metrics.py       # Aggregate per-AOI metrics
  risk_model.py    # Rule-based / ML risk scoring
  api.py           # FastAPI app
  config.py        # Paths, constants, thresholds
frontend/
  src/
    App.tsx       # Main React app
    MapView.tsx   # Leaflet map with AOIs
    api.ts        # Fetch helpers
tests/
  test_ndvi.py
  test_metrics.py
  test_risk_model.py
ARCHITECTURE.md
README.md

6. Core components
6.1 Ingestion (ingest.py)
Responsibilities:

Open raster files with rasterio.

Extract red and NIR bands as numpy arrays plus metadata.

Load AOIs from a GeoJSON file with GeoPandas and reproject to raster CRS.

Key functions (sketch):

load_raster_meta(path: str, red_band: int, nir_band: int) -> RasterMeta

load_bands(meta: RasterMeta) -> tuple[np.ndarray, np.ndarray]

load_aois(geojson_path: str, target_crs) -> gpd.GeoDataFrame

6.2 NDVI and change (ndvi.py)
Responsibilities:

Compute NDVI from red and NIR bands.

Compute delta NDVI between two NDVI rasters.

Key functions:

compute_ndvi(red: np.ndarray, nir: np.ndarray, nodata: float | None = None) -> np.ndarray

compute_delta_ndvi(ndvi_before: np.ndarray, ndvi_after: np.ndarray) -> np.ndarray

6.3 Metrics per AOI (metrics.py)
Responsibilities:

Clip NDVI / delta NDVI rasters to AOI polygons.

Compute summary statistics and histograms per AOI and date.

Key functions:

summarize_ndvi_for_aoi(ndvi: np.ndarray, aoi_geom, transform) -> dict

summarize_delta_for_aoi(delta_ndvi: np.ndarray, aoi_geom, transform) -> dict

compute_histogram(ndvi: np.ndarray, bins: int = 20) -> tuple[np.ndarray, np.ndarray]

6.4 Risk model (risk_model.py)
Responsibilities:

Turn per‑AOI metrics into risk scores/levels.

Variant A: pure rule‑based (no ML):

Example threshold logic using mean and percentile of delta NDVI.

Variant B: simple clustering:

Run k‑means clustering on pixel‑level features like [ndvi_before, ndvi_after, delta_ndvi] to label “degraded” vs “stable.”

Key functions:

assign_risk_level(mean_delta: float, p10_delta: float) -> tuple[float, str]

Optional: cluster_risk_scores(features: np.ndarray) -> np.ndarray

6.5 API (api.py)
Responsibilities:

Provide a minimal REST interface over the pipeline.

Endpoints (MVP):

POST /run-analysis

Request:

raster_before_path: str

raster_after_path: str

aoi_geojson_path: str

Response: list of AOIs with metrics and risk.

GET /results

Returns AOIs as GeoJSON with risk_level, risk_score, and key metrics in properties.

7. Frontend
7.1 Map and interaction
React (or plain JS) app using Leaflet / React‑Leaflet.
​

Fetch AOI GeoJSON from /results and style polygons by risk_level (green/yellow/red).

On polygon click, show a small info panel with:

mean NDVI before/after,

mean delta NDVI,

risk level and score.

7.2 API client (frontend/src/api.ts)
getResults(): Promise<GeoJSON.FeatureCollection> – calls backend /results.

8. Configuration (config.py)
Paths to default rasters and AOIs.

NDVI and delta NDVI thresholds for classification and risk rules.

Histogram bin counts.

Example constants:

DELTA_NDVI_HIGH_RISK_MEAN = -0.1

DELTA_NDVI_HIGH_RISK_P10 = -0.2

DELTA_NDVI_MEDIUM_RISK_MEAN = -0.05

9. Testing strategy
test_ndvi.py – unit tests for NDVI and delta NDVI using small synthetic arrays.

test_metrics.py – tests clipping and summary stats using toy rasters and simple polygons.

test_risk_model.py – tests risk thresholds and any clustering‑based risk mapping.

10. Limitations and extensions
Limitations:

Two dates only, no full time series.

NDVI‑only vegetation metric; ignores other indices and sensor types.

Simple heuristics / basic clustering rather than robust, validated models.