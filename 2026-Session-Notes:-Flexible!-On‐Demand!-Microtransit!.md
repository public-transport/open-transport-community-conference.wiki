## OTCC 2026 - Session 6 - 09.10.2026



### Purpose

*Open discussion about emerging on-demand/flexible transport modes, how those are represented in data standards and how they are shown/used in traveller information apps and websites. Discussion topics include:*

   * What flexible/on-demand modes are your organizations modeling in your datasets and displaying in your apps?
   * What data standard(s) are you usuing to represent that service?
   * What is the user experience for those transport modes in your apps/websites?
   * What are strenghts of the current approach?
   * What are weaknesses of the current approach?


### Notes

   * Arcadis currently supports agencies in North America implementing flex and microtransit data
   * Flex data can cover many use cases, can be difficult to show all of these
       * Fully flexible routing
       * "Deviation" routing with defined main route
   * Eligibility rules
       * In Netherlands, there are strict rules about eligibility
           * For example, cannot use flex if fixed route is coming within 30 minutes
   * Some agencies trying to use GTFS-Flex to model their paratransit service
   * Skanetrafiken defines certain areas where flex is not allowed
   * Trondheim has flex service targeting people with special needs
       * Rural areas have flex service targeting everyone
       * This difference is noted on the client-end; OTP handles routing the same for both
   * Norway has around 200 flexible routes
   * Eastern Germany has program where taxi companies opt in to operate as on-demand service (https://www.primaplusoev.de/)
       * Evaluate "cost" of flexible service on basis of availability of fixed route transit
           * If outage occurs in fixed route, this lowers the "cost" of flexible taxi service
   * Operators struggle to define duration factors and offsets
       * These values help configure how "competitive" flex routing is compared to fix route
   * Some systems plan trip initially with Netex flex feed, then check "true" availability with the provider's booking system
   * Some governments have separate flex and fixed route vendors, but fund both
       * Other governments fund one transit agency that runs both
           * This transit agency has an incentive to offer as little flex service as possible, cost-wise
   * What does the future of on-demand transit look like?
       * Development of autonomous vehicles


Could we perhaps have a screenshot of the proposed algorithm, that decides on whether to show the user the on-demand transport (or only the public transport)? Or a contact info would also do. -> if https://www.primaplusoev.de/ https://github.com/motis-project/prima is meant by this, get in touch with MOTIS people, e.g. Felix

https://annuel.framapad.org/p/otcc2026-session-6-1
