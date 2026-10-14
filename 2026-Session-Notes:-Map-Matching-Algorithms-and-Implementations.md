
**We are collecting Mapmatching Problems!**

**Write down your mapmatching problem here.** During the session, we will break out into groups and try to tackle your problem! Here are some example problems to get you inspired:

   * I suspect that public benches are more complete in Apple Maps than in OpenStreetMap. I want to match benches existing in both maps so I can find ones that are missing (thus cannot be matched).
   * I have GPS and vibration data from bicyclists. I want to match the GPS data to OSM roads (not necessarily real-time) so I can contribute to OSMs road quality data.
   * I have inaccurate realtime GPS data from train riders. I want to match this data with the OSM train network to tell them whether they are on time compared to previous train rides.



## Problems

### Line

   * Sequence of coordinates (e.g. GPS traces) snapping to roads / ways.
   * I have GPS and vibration data from cyclists. I want to watch GPS data (not realtime) to OSM to contribute to road quality data.
   * Schematic drawing of street intersections mapped to OSM.
   * Shape generation: snapping the start / end points to the rail network.
   * Nice and simple algorithm without any Markov Chains, just simple Dijkstra: Eisner, Jochen, et al. "Algorithms for matching and predicting trajectories." *2011 Proceedings of the thirteenth workshop on Algorithm Engineering and Experiments (ALENEX)*. Society for Industrial and Applied Mathematics, 2011. [https://ad-publications.informatik.uni-freiburg.de/ALENEX\_matchpredict\_EFHSS\_2011.pdf](https://ad-publications.informatik.uni-freiburg.de/ALENEX\_matchpredict\_EFHSS\_2011.pdf)
### Network

   * We want to watch whole "networks", e.g. cycle network based on INSPIRE data to OSM for comparison / QA.
   * I'd like to conflate official bicycle network data (i.e. its attiributes like road with surface, type of infrastructure) with OSM road network, to improve routing or do QA.
   * Our Map is based on links and nodes. Often we find a mismatch in the actual street vs the one in our system, which then have to be fixed by hand.
   * Hiking Paths from "official" source like swisstopo need to be map matched to OSM — and vice versa.
   * GIS layer from city → OSM (line to line matching)
   * Matching data without stable identifiers.
### Live

   * We want to watch live (realtime) data to OSM for live rerouting: Datex II GML; GeoJSON; FCD-Data; OpenLR.
   * I have inaccurate real-time GPS data from train riders. I want to match this data with the OSM train network to tell users whether they are on time.
   * I'd like to decode a road closures linear location given as OpenLR representation to a coordinates linestring derived from OSM and vice versa.
   * Which train is passing through which construction work given coordinates (start/stop) of each train and construction site.
   * In a dense urban area, a transport agency only gave you [many?] GPs feeds of their vehicles — and they want a TripUpdates feed. You have their GTFS but it doesn't have shapes.
### Points

   * Compare public transport stop data (Atlas to OSM).
   * I match official stops data with OSM data.
   * Matching stop data from multiple datasets (GTFS, OSM).
   * I suspect that benches are more complete in Apple Maps than in OSM. I want to match benches so I can find the ones missing.
   * What is the best way to match count data to these (position) links and nodes in our system. We have some positional data that is maintained by hand.


https://annuel.framapad.org/p/otcc2026-session-3-4