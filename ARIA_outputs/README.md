# Hualien County Evacuation Shelter Terrain Risk Analysis

## Project Background
This project aims to assess the terrain-related risks for evacuation shelters in Hualien County, Taiwan. By integrating high-resolution Digital Elevation Models (DEM), river network data, and shelter locations, we identify sites vulnerable to steep slopes or proximity to water bodies. This analysis supports disaster management and urban planning for enhanced community resilience.

## AI Diagnostic Log

### Zonal Stats NaN
- **Issue**: Encountering NaN or null values during zonal statistics extraction.
- **Solution**: Ensure strict CRS alignment (e.g., EPSG:3826) between the raster (DEM/Slope) and vector (Shelter Buffers) datasets. Additionally, explicitly handle NoData values (e.g., -32767) using `rioxarray` or `numpy.where` to mask invalid pixels before performing calculations.

### Memory Management
- **Issue**: Memory overflow when processing large-scale or high-resolution rasters.
- **Solution**: Implement windowed reading or tiling strategies. Use `rioxarray`'s chunking capabilities or process data in smaller spatial blocks to minimize RAM footprint when handling the 20m Hualien DEM.

### Slope Precision
- **Issue**: Inaccurate slope degree values due to unit mismatches.
- **Solution**: Verify that horizontal (X/Y) and vertical (Z) units are consistent (both in meters). If the DEM uses a different Z-unit, apply a Z-factor during gradient calculation to ensure the `arctan` function produces correct slope angles in degrees.
