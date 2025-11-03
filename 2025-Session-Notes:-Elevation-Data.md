MOTIS currently using the SRTM



Data sources
- SRTM: 300GB 30m grid, 30m vertical error, angle dependent
- Copernicus: 30m grid, but improved vertical error
- Mapterhorn - 50G vector tiles: Copernicus + local high resolution Lidar scans (up to 1m)
- [https://opendem.info/](https://opendem.info/)
- [https://sonny.4lima.de/](https://sonny.4lima.de/) - possible license issues, intransparent process




EU regulations requiring publishing this

License considerations when combining height data sets

HeiGit has a tool to annotate OSM data with elevation data: osmtransform (see also their FOSSGIS talk about this)



SRTM OSM Enrichment: 
- [https://github.com/GIScience/osm-transform](https://github.com/GIScience/osm-transform)
- FOSSGIS25 Workshop: [https://github.com/GIScience/osm-transform-workshop-FOSSGIS-25](https://github.com/GIScience/osm-transform-workshop-FOSSGIS-25)

    

Elevation data is basically raster data, would there be better ways such as a 3D model to massively reduce storage space, as we mainly care about elevation changes, not flat areas

Extreme case example: approx. 500 GB storage for 1 state in Austria (resolution: 0.5m×0.5m)



OSM horizontal error rate can be within a couple of meters, so 1m Lidar data alignment can be a problem, some areas are working on fixing alignment



How often do we need to reprocess this? Elevation data is pretty static

Can we update the data only where changes happen? (Continuous update)



Building a complete grid can be done once, so it can be more expensive. Using the data should be cheap.



What resolution is required for which use case? What is "good enough"?



Currently not supported use cases for elevation data in MOTIS:
- hiking: more realistic estimation for areas with high elevation


[Note pad](https://annuel.framapad.org/p/otcc2025-6-2?lang=en)