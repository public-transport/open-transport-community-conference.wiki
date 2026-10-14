

Problem: currently, there is no repository for user-provided data. 
How could this be organized, what sort of data can be get as a crowd?

## What sort of data can be get as a crowd?
|                        |                                               | Real time data|
|------------------------------------|---------------------------------|--------------------------|
|* Seat Maps/Train amenities.   |   Wrong stations                                             | Crowd level
|* Compositions                           |          Line / route numbers                                     | Delays
|* Track/platform assignments |                    | Cancellations
|* predicted crowd levels           | | Space availability
| station layout/ Facilities / IDs / OSM                   |                                                   | Toilet working
| Photos of trains                        | | Realtime status of infrastructure (elevators / lifts)
| Station staffed?                      |                                                    |
| Opening hours                        |                                            | Restaurant open
| Ferry data                               |                                            | Disruption reason
|                                                  |                                           | Change of Track/Platform
|                                                  |                                          | Are there ticket inspectors?
                                                  
## What sources exist already? 
* OSM (sometimes difficult to contribute for non-experts)
* Wikidata (sometimes hard to query)
* VagonWeb (license issue?)
* [AIS Stream](https://aisstream.io/)
* Bahnvorhersage.de (for realtime data)

## How could this data be sourced? How can it be collected, how published?
* Only source objective data, to avoid disputes. But "objective" may be disputed
* Not for all this information, OSM is the right system to collect the data
* Transitous uses crowd sourced delay data
* Apps asking which train someone is on and if user wants to provide information e.g. regarding crowdednes

## How to collect
* Journey planners
* Journey loggers
* OSM
* New vagonWeb
* Train modeller community, which models trains in e.g. Bender
* Collect unstructured data, in the hope to structure it later

## How it can be published?
* Existing data standards should be used (e.g. crowdedness level in SIRI/GTFS-RT)
* Ideally augment existing feeds with add on data
* NeTEx, even if "it's a terrible format, but the one we have"
* OpRa

## Legislation
In EU: EU Reg 2019/1029 
[German IVSG](https://www.gesetze-im-internet.de/ivsg_2026/BJNR0940B0026.html)

## Possible next steps
* Register a domain  (e.g. open-transit-data)
* Create a matrix-channel (name TBD)
* One suggestion, start a international stop database
* Co-operate with operators, enable them to contribute e.g. to OSM
* Create tools which makes it easier to produce good data.

## How about licensing ?
* Some are open, some a reluctant
* Some will invoice you for assembling the data

https://annuel.framapad.org/p/otcc2026-session-1-3
