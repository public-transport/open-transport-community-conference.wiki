## Collection of "Open" Data sources:

   * [Heag Mobile Live Map](heagmobilo-live.geomobile.de)
       * offers vehicle IDs and therefore one can derive the vehicle class (old high-floor stock vs newer rolling stock → accessibility with wheelchair)
       * implementation does a HTTP request every second, they can ddos themselves ;)
       * logging three months takes abuot 3 GB data
   * [S-Bahn Munich Live Map]([https://s-bahn-muenchen-live.de)](https://s-bahn-muenchen-live.de)) made by Geops (behind [https://travic.app/)](https://travic.app/)) and using Websockets
   * Finland publishes almost every train, even cargo trains, except if operators (e.g. military) disagree.
   * UK publishes passed signals, not geographic locations: [https://traksy.uk/live](https://traksy.uk/live), for London Paddington: [https://traksy.uk/live/M+25+PADTON](https://traksy.uk/live/M+25+PADTON) (on track level in the station!)
   * Vehicle Map in Norway: [https://vehicle-map.entur.org/](https://vehicle-map.entur.org/), offers details about the trip, operator etc.
       * They have an GTFS-RT feed, too.
       * [https://github.com/entur](https://github.com/entur)
       * No prognosis are calculated. That would use the SIRI-RT format.
       * SIRI-VM format (part of NeTeX).
       * [https://github.com/entur](https://github.com/entur)
       * The drivers logs in at the start of the trip.
   * Czech train system: [https://grapp.spravazeleznic.cz/](https://grapp.spravazeleznic.cz/)
   * Finnish trains system: [https://juliadata.fi/map/view?mode=trains](https://juliadata.fi/map/view?mode=trains)


## Projects/Apps/... using/displaying realtime location data:

    



## Discussion

   * live position on ICE Portal and bahn.expert relies on GPS, therefore no updates in the tunnels
   * In Hungary, the live map was taken down on request of the Ministry of Interior because it shows how late the trains are. 
   * Reason why to record historic real-time data:
       * answering complaints about buses running on the wrong route/being too early
   * Why is live data not published?
       * security concerns
       * nobody asked
       * too avoid being finded for leaving a stop too early
       * It was not asked during tendering process.
       * The data is not perfect.
           * Counter argument: No data is perfect.
           * "Humans are the perfect machine to interprete shit data." They can interprete data and discard low quality information.
       * just not a priority for the company
   * Reasons to publish it:
       * Checking about busses taking wrong routes, etc
       * Better customer information
       * Stuttgart:  mandated by policy (put it in contract/Verkehrsvertrag)
       * Forced by EU Transport Intelligence Directive

   * Tell companies that is has an actual value
       * practical use cases, customer benefit
       * external vendors can show detours, infer predictions – maybe not filter the positions to much, so they can do smart things with it -- [https://transitapp.com/](https://transitapp.com/)
           * gamified to share phone locations, to improve data crowd-sourced
   * pollution mapping, other environmental mapping, by putting gps trackers + environment sensors on busses etc ([Karlsruhe Aero-Tram](https://www.kit.edu/kit/21436.php), busses in Geneva)
   * Storing historical vehicle data
       * recommendation to use PostgreSQL with PostGIS
       * recommendation to use CouchDB claiming PostgreSQL and PostGIS compatibility
       * [https://data.datalibrary.uk/transport/BODS-ARCHIVE/gtfsrt/](https://data.datalibrary.uk/transport/BODS-ARCHIVE/gtfsrt/) England and Wales historical GTFS-RT data
       * [https://carto.tchoo.net/](https://carto.tchoo.net/) SNCF estimated position map stored in ClickHouse. carto GRAOU has real positions but is SNCF internal :(
       * [https://data.entur.no/dataset/realtime\_siri\_et](https://data.entur.no/dataset/realtime\_siri\_et) Norway historical data


   * Mapping realtime data to tracks / roads
       * [https://archive.fosdem.org/2025/schedule/event/fosdem-2025-4319-post-processing-gnss-train-positions/](https://archive.fosdem.org/2025/schedule/event/fosdem-2025-4319-post-processing-gnss-train-positions/)
       * [https://github.com/cyang-kth/fmm](https://github.com/cyang-kth/fmm)



[Note pad](https://annuel.framapad.org/p/otcc2025-2-1?lang=en)