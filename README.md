# Drought monitoring in Marsabit County, Kenya (1981-2025)

**Question:** Which years had the worst rainfall shortfalls in Marsabit, where in the county, and did vegetation respond?

## Data
- CHIRPS daily rainfall, 1981-2025 (summed to monthly), via Google Earth Engine
- MODIS MOD13Q1 NDVI, 2001-2025 (monthly mean, averaged to the CHIRPS ~5.5 km grid)
- Marsabit boundary: geoBoundaries ADM1

## Method
1. Exported monthly CHIRPS rainfall for Marsabit (540 months, 66x68 pixels).
2. Percent of normal and Standardized Precipitation Index (SPI-3, SPI-6, SPI-12), gamma fit, 1981-2010 baseline.
3. Validated against known droughts (2000, 2009, 2011, 2017, 2021-22).
4. Pixel-level SPI-6 maps for the worst years.
5. NDVI anomaly (vs 2001-2020 monthly average) compared with SPI-6 per month and per pixel.

## Findings
- 2011 was the most severe rainfall drought and affected almost the whole county; 2000 and 2009 were also clear.
- County-average SPI showed 2016-17 and 2021-22 only as mild-to-moderate, but NDVI anomalies for 2022, 2016 and 2017 ranked among the worst of 25 years.
- Rainfall and vegetation agree overall (county correlation 0.71 at no lag; median pixel correlation 0.53).

## Limitations
- CHIRPS is satellite-plus-gauge data with few gauges in this region.
- Along the western edge of the county, vegetation does not follow rainfall (r < 0.3, ~7% of pixels, masked on the final maps), so drought patterns there are uncertain.
- This analysis shows rainfall and vegetation patterns only; it does not test impacts on livestock or people.

## Files
- `notebook.ipynb`: full analysis
- `marsabit_final_maps.png`, `marsabit_summary_chart.png`: results