The goal of the cities-indicators framework consists of proposing a standardized structure to calculate geospatial indicators and metrics for cities.

# City

# Layers

# Indicators

- Every indicator is defined in a separate class in the `indicators` module
- An indicator class contains optionally a list of parameters that are used for calculating the indicators (e.g. resolution, specific threshold...) and obligatory a `calcualte` function that specify the zonal statistics operations needed for the calculation
- The `calculate` function is mainly composed of two parts:
  - loading the data layers needed for calculating the indicator. These data layers should use the respective `layers` modules imported in the indicator class
  - Applying some zonal statistics operations to calculate the metric
  - It returns the indicators values joined with the cities polygons identifiers




