- NeTEx, together with SIRI and OpRa is part of the Transmodel EU standards family

- Transmodel defines the vocabulary used in the other three standards (e.g.: a station is called STOP PLACE)

- NeTEx consists of six parts:

    - part 1: network description schema (stations, tracks, …)

    - part 2: timetables/schedules schema

    - part 3/5 other schemas

    - part 4: common european profile for publishing schedules (EPIP - european passenger information profile=

    - part 6: common european profile for describing accessibility (EPIAP - european passenger information accessibility profile)

- profiles define a sub-set of netex schema to be used for a specific use-case

- several countries have their own profiles, not all are comatible with the european profiles (EPIP, …)



- NeTEx' schema definition is available on github: [https://github.com/NeTEx-CEN/NeTEx](https://github.com/NeTEx-CEN/NeTEx)

- In theory, the schema is all you need, but it's a bit complex, and sometimes it can be hard to tell which elements to use for modeling an object just based on the schema descriptions

- Reading the official documentation ("the CEN standard") makes it much easier

- However: You have to buy the official standards from local norm authorities (DIN, …)

- The main part of the documents is always in english (besides a glossary that is appended in the local language), so buying it from the Latvian standards authority can be much cheaper (10x) than in western europe, with the document being mostly the same

- Change: Apparently, since recently, you can download the standard for personal use from national place for free:

   * - The previous version (not 2026) is now referred to in EU law, meaning that it's an "Harmonized Standard". Harmonized Standards are available for consultation for free from your national standard organization.
   * - Most of them have a website that lets you view the standard online. ČSN lets you actually download it as a PDF, for personal use (you need to sign up to their website, but it's free): go to [https://hen.agenturacas.gov.cz/normy/](https://hen.agenturacas.gov.cz/normy/) and search for "CEN/TS 16614". "CEN/TS 16614-4" is the EPIP, and "CEN/TS 16614-6" is the accessibility one.


- Regarding the content of the standards documents:

    - The text (especially in parts 1-3, 5) can be a bit overwhelming, but they contain some very useful diagrams, charts and tables. Focus on these while skipping through the standard.

    - For the profiles (EPIP/EPIAP), the text is much more useful. If you have time to fully read through any of the parts, definitely read the profiles (part 4, 6)

    - The profiles include detailled explanations on how to model certain objects (e.g. lifts in EPIAP) and lots of examples



- The NeTEx schema is difficult to read. To know what attributes you can have on a station you migth need to open 20 files

- A more usable HTML rendering can be found here: [https://data4pt.org/NeTEX/GraphicKit/Documentation\_of\_reduced\_XSD.html](https://data4pt.org/NeTEX/GraphicKit/Documentation\_of\_reduced\_XSD.html)



- Changes to the standard are discussed in the working group forum: 3.basecamp.com

- This is where to ask questions, and suggest how to edit.

- Everyone can be added to Basecamp



## Q and A



- Q: Is it a good idea to send pull request for improving documentation.

- A: Yes, do that! Only potential problem: Some of the XML is derived from UML. Unclear how things are updated in UML from XML



- Q: Is there a reference implementation for NeTEx?

- A: It's not a thing you can take from the shelf. You need to make a few choices. Java bindings exists. You need to fill it with life to a higher extent than GTFS. Different countries use the standard in different ways

 

- Q: Did other countries implement similar APIs to OpenStation?

- A: Somewhat, but to different extent. Most provide station data as part of their schedule, not separated. Examples could be: Norway, Switzerland, Austria



- Q: Isn't there something the ERA (european railway agency) is doing with the data?

- A: Yes, they are working on the "ERSAD" database, which will merge the datasets by railway operators. It is based on Entur software, but as of Oct 2026, there is no way for DB InfraGO to deliver data into it ([https://ersad.data.era.europa.eu/)](https://ersad.data.era.europa.eu/))



- Q: Is it possible to access Mobilithek datasets without login?

- A: Yes, thats possible, and already the case for OpenStation (see [https://github.com/dbinfrago/openstation-docs)](https://github.com/dbinfrago/openstation-docs)). However, the dataset provider has to enable it.



- Q: Transitous would be interested to match elevators in OpenStation (and other NeTEx/SIRI data) to OSM. Is there a general way to achieve the matching?

- A1: In the Netherlands, there is an ID visible in the elevator which can be used in OSM and can be resolved (as a secondary key) in the dutch datasets.

Examples:

- metalic plate [https://drive.google.com/file/d/1T13DurDdEiCwUUQBBZTHqD6FDhWaEWMb/view?usp=sharing](https://drive.google.com/file/d/1T13DurDdEiCwUUQBBZTHqD6FDhWaEWMb/view?usp=sharing)

- sticker [https://drive.google.com/file/d/1asjDfM6YL001UYOXjzBieeoCP9HiNXW6/view?usp=sharing](https://drive.google.com/file/d/1asjDfM6YL001UYOXjzBieeoCP9HiNXW6/view?usp=sharing)

    



- A2: In germany, there is no operator-independent tag on OSM yet, only DB legacy ids for now. However, NeTEx uses namespaces for its IDs to guarantee uniqueness, meaning that all NeTEx IDs are unique URLs. Potentially, one could put these into OSM.



- Q: Are meta stations included in OpenStation?

- A: No, since they are not too relevant to DB InfraGO. However, every station includes its municipality id (Allgemeiner Gemeindeschlüssel / AGS) which allows grouping by city



Feedback: From a Swiss perspectiv standardization is done before hand

   * - We need the least common denominator
   * - And that different countries can extend
   * - For the accessibility, the least expressive way is not useful for the user.


- Q: Is NeTEx only used in Europe?

- A: Australia and USA maybe, also: the term "european profile" means that it is international, in opposition to the "national" profiles, not necessarily meaning only Europe



- Q: Do EU regulations require publishing only in NeTEx v1 (NeTEx v2 is out since 2026 - mostly small changes though), or can more up-to-date versions of the standards be used?

- A: Regulation allows usage of a newer version



- Q: How is data collected at InfraGO?

- A: Ideally when there's construction. Sometimes it needs to be done afterwards from a desk, or sending out people with a measuring tape. Looking at documentation or guessing. Lidar from trains could be used to measure platform heights. Netherlands perspective: Height often changes because of the soft soil, it migth stop being accessible, so updating is important there.



- XSD Explorer: [https://xsdexplorer.com/](https://xsdexplorer.com/)


https://annuel.framapad.org/p/otcc2026-session-4-1

