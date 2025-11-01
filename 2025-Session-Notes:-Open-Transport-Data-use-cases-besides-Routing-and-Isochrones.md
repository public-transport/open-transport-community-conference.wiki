Session proposal: [https://github.com/public-transport/open-transport-community-conference/discussions/12](https://github.com/public-transport/open-transport-community-conference/discussions/12)



Michael presents his work on isochrones that is integrated into MOTIS and Transitous. The advantage over Chronotrains is that the latter only considers trains, whereas the former has information on all transport modes.



Christian showcases [https://direct-trains.eu](https://direct-trains.eu) as another example use case.



Oliver presents some of his work: [https://github.com/public-transport/open-transport-community-conference/discussions/12](https://github.com/public-transport/open-transport-community-conference/discussions/12)

[https://compute.olie.science/agg/?transport#x=20.1706\&y=46.3020\&z=11.9227](https://compute.olie.science/agg/?transport#x=20.1706\&y=46.3020\&z=11.9227) shows the population count that can be reached on public transport within 60 minutes.

[https://compute.olie.science/expo/?data=2025-05-06/lunchtime#x=9.7248\&y=49.5769\&z=4.2079](https://compute.olie.science/expo/?data=2025-05-06/lunchtime#x=9.7248\&y=49.5769\&z=4.2079) shows the number running transports during lunchtime as a fraction of the peak number.

[https://compute.olie.science/expo\_dir/](https://compute.olie.science/expo\_dir/) list of maps

[https://o.blanthorn.com/population-around-a-tile/map](https://o.blanthorn.com/population-around-a-tile/map) H3 population grid

[https://compute.olie.science/iso/](https://compute.olie.science/iso/) isochrone toy

[https://masto.ai/@bovine3dom/media](https://masto.ai/@bovine3dom/media) mastodon 

[https://github.com/bovine3dom/gtfs\_ffs/](https://github.com/bovine3dom/gtfs\_ffs/) github



Oliver presents projects he knows:

[https://mapr.mobi/share/107b1f0a-01ac-4ae9-9d4a-8c3f16d7f015](https://mapr.mobi/share/107b1f0a-01ac-4ae9-9d4a-8c3f16d7f015) shows the amenities that can be reached by walking, cycling and public transport (Germany only for now).

[https://marcochitti.substack.com/p/getting-bus-priority-right-lessons](https://marcochitti.substack.com/p/getting-bus-priority-right-lessons) has charts of average tram speeds per line for some cities.

Norway and Finland publish railway schedules as space-time diagrams: [https://www.banenor.no/for-deg-i-bransjen/togselskap/kapasitetsfordeling/daglige-rutegrafer/](https://www.banenor.no/for-deg-i-bransjen/togselskap/kapasitetsfordeling/daglige-rutegrafer/)

[https://juliadata.fi/](https://juliadata.fi/)



Discussion ensues on the topic of real-time data on vehicle occupancy and train formation. While operators collect data, no open data exists to our knowledge.



GTFS Occupancies extension proposal: https://docs.google.com/document/d/1uGpx39_ZrF9lZ8z3d-NOb4kN5_2rCs-Z4TQ3uorusnI/edit?tab=t.0#heading=h.ktb83ef1u79u

GTFS Vehicles extension proposal: https://docs.google.com/document/d/156RiBjI6FnWJvO8_XWX11Q9nLdOiBdS_rilA-oamlv8/edit?tab=t.0#heading=h.ac0wjxpkjnfo



Covered use cases:
- Population in an area
- Last scheduled trains in an area
- Trains running during lunchtime
- Urban planning
- Filter by activities and use cases, e.g. for 15 minute city
- …

    

Possible use cases:
- Which trains can be taken with a given ticket?
- How many stations can I reach + number of departures + quality of connections (e.g. vie colorcoding or size)
- To optimize footpaths
- Show train status: Occupancy, Quality of service, …


Approaches to measure occupancy:
- Count people entering and leaving per stations (pilot project)
- Assume places are occupied if light barriers are blocked (pilot project; does not work, when windows are wet, e.g. during rain, or sprayed)


Approximate duration for computation:
- mapr.mobi(?): 15 hours


TODO:
- Create a list of interesting projects, e.g. on GitHub



[Node pad](https://annuel.framapad.org/p/otcc2025-4-4?lang=en)