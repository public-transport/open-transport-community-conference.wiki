

Intro by **Ilya Zverev **from Estonia:

* problem: when going to a region/city for the first time, an inexperienced user has a lot of questions: what kind of ticket do I need? Where can I buy it? Can I buy from the driver, or do I need to find a ticket-vending machine? Are there zones? Can I use my credit card for tapping in? If yes, do I need to tap out?

* "solving ticketing is a project for a lifetime"

* representing fares in GTFS doesn't really work: first version doesn't work, second version is too complicated

* why not create a "Wikipedia of ticketing" ?

* looking at the "Bern" page on Wikivoyage --> has some important information, but at the same time too short and too long

* Ilya created a few short "How to" pages for some public transport systems, e.g. Elron trains in Estonia: [https://github.com/Zverik/gtfs\_binary\_server/blob/main/feeds/meta/ee\_elron.md](https://github.com/Zverik/gtfs\_binary\_server/blob/main/feeds/meta/ee\_elron.md)

* End goal: some kind of app that shows users a "how to" use a city's/region's transit system



Discussion:

* participants think this is useful, information is often hard to find

* how detailed should it be?

   * * "there are maybe 30 dimensions, but not 300"
* "deciding what's important is hard" --> information about child fares, groups, ...

* maybe it would be good to start with the most minimum information useful for the most people

* how to maintain this? Things change all the time



* structured form / free text?

* good example for free text: Interrail Wiki [https://interrailwiki.eu/](https://interrailwiki.eu/)

* free text can be structured as well

* debate on the structuredness

* "StreetComplete" for public transport ?



* Ilya: who writes this? where do we host it?

* maybe getting started with a MediaWiki instance

* for end users: needs to be intuitive

* extension of Wikivoyage? / Wikipedia / CityMappers / Transitous

* ideally should be integrated into e.g. journey planners

* export / copy function: to paste on a conference website, message to a friend, ...

* shouldn't be a duplicate of official website



elements:

    * interface for users

    * interface for editors

    * database with the information

    * integration / summary



## Ilya's notes:



   * tap in-tap out!
   * bank card - children cannot use it! 
       * not all banks too.
   * stamping tickets in France
   * really hard to find relevant info on an ofcicial website
   * structure *some* things like if you can use cEMV 
       * example is creative commons license chooser, questionnaire
       * because not everyone is a writer
   * structure can communicate a good overview, with icons for example, "yes, but..."
   * once you have building blocks, it's easy to set up info displaying 
       * UX example: alternative.to
       * interrail wiki (too wordy still)
   * if we don't structure, end users cannot see what's important
   * danger of coming up with a very long structure
   * date of last verification "still works" (like SC/ED)
   * getting started is importanter
   * maybe an interactive small website for navigating in a city? 
       * or static idk
       * with external links so that conferences may link to date
   * CityMapper might have a kind of this, PDF about a city??
   * also interface to *import* information friendly to people?
   * TRACTION
   * the point is not to duplicate official websites
   * tourist websites often are pretty good
   * data sholud be easily scrapable by LLMs
   * trust: who guarantees that the info is true?
   * we need to get info everywhere: not just AI, but also Google Maps etc
   * Up to date info is still crucial and last verification date
   * we could use LLMs to check if something changed and flag to our system
   * ticket prices change too often sometimes, so we can leave them out and just link, important is how to buy one
   * this approach might be obsolete because there's an effort to integrate this into apps.
   * many people don't use buses because they don't know how to.
   * locals don't need this information and prob won't write it, but they can verify
   * if that catches up, tourist agencies can update it.
   * we should show V1 of our pages to city officials still.

https://annuel.framapad.org/p/otcc2026-session-2-2