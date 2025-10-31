Slides: [https://lonvia.de/open-transport-2025/opentransport2025.pdf](https://lonvia.de/open-transport-2025/opentransport2025.pdf)

Session board: [https://lonvia.de/open-transport-2025/session-board.jpg](https://lonvia.de/open-transport-2025/session-board.jpg)

    

#### Notes

Definitions: Forward Geocoding (Full search, **search-as-you-type**), Reverse Geocoding

Focus: "search-as-you-type"



Relation between Nominatim and Photon:

* Nominatim: OSM Data Processor (main part) + Search fronted (full search query only)
* Photon: Search fronted using OpenSearch database

Recent features (Photon):

* JSON based data exchange format
* Result filtering


Discussion / Topics:

* Copy of city names in other continents: "Paris, Texas"
* Group / sort by relevance of stations
  * Number of routes
  * Modes of transportation
  * Number of departures
  * amenities
  * ranking provided by infrastructure operator (e.g. [https://de.wikipedia.org/wiki/Preisklasse)](https://de.wikipedia.org/wiki/Preisklasse))
* Grouping of results - connection to routers
  * parent places
  * also relevant for event locations
* Distribution: 50% looking for stations in transport maps / 50% looking for adresses
  * Maybe because station search seems to work better
* Groups of stops as targets for cities (Oslo, Paris, Berlin, ...)
* Context of app feeded into the geocoder ("boosting of specific types")
* **multiple** "focus points" instead of single "location bias"



Interoparation Geocoder / Router
* OSM-ID / StopPlace-ID => IFOPT / DHID
* Exchange of "relevance of stations"



Results:
* categories
* full-geometries
* entrance points: ski-slopes, hiking-routes, bike-routes
* force exact typing (e.g. with quotes)


[Note pad](https://annuel.framapad.org/p/otcc2025-4-2?lang=en)