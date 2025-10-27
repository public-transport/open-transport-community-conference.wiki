Mobility Data systems.csv

- hard to maintain, feeds might not work or are rate limiting etc
- being replaced by the Mobility Database (with API), which also checks whether feeds work

[https://citybik.es/](https://citybik.es/)

- predates GBFS, started in Barcelona and grew from there
- can access data from non GBFS providers, and exports those as GBFS
- can ingest GBFS but transforms into its internal format, but contains links to the original source, as some details get lost in the process

[https://brezavta.si/](Slovenia)

- also has adapters for local non-GBFS operators and produces GBFS for them to feed their OTP/Motis
- more detailed than official feeds, which requires a way to disambiguate those duplicated feeds



Publishing often only happens when required by the city, so this needs to be added as a requirement to public tenders.



Mobility Database can model unofficial feeds, but currently lacks the link back to the official feeds, so we know which feeds contain the same data.



How are feeds with credentials managed? The Slovenian team has permission to publish feeds but not API keys.



Modelling seasonal closure of feeds/sharing systems: possible spec extension? or missing use of opening hours?



The Slovenian team has an extension to flag broken bikes.



citybik.es separates feeds into smaller areas but also has a global integrate feed (15MB)

- explore whether we can connect MOTIS to citybik.es' zeromq queue


[Node pad](https://annuel.framapad.org/p/otcc2025-1-3?lang=en)