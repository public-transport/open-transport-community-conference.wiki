

   * Gather support for GTFS extension proposals


Existing ideas/proposals:

    * Notices (static) - vs alerts that do not cover the entire timetable span

    * stop amenities (benches, covered, heating, etc)

    * service\_id field to transfer.txt (not as primary key - no variants, only restrictions)

    * reference of RT to static (feed\_version) - current practical approach: match trips between two versions from static feed, so that RT can be matched against both. standard says (trip) ids should be stable - in practice not the case. -> at least make feed\_info mandatory?

    * RT shapes wording

    * reservation required: booking\_rules?  

    * on-board restaurant, etc. -> notices? but how to use icons? -> categories, also other use cases that need machine readable flags/information. current notice proposal could be left as is (just free text), and add category afterwards (make sure that it is forward compatible like that!). GTFS vehicles standard may cover vehicle properties

    * extended route types. new column to avoid "breaking change"? easy, but not completely obvious mapping back to simple route types. possible licensing issue with standard that extended route types have been taken from? also in NeTEx. should not be copyrightably. 20% of feeds in Mobility Database use extended route types.

    * route\_{short,long}\_name, trip\_short\_name, which one to show? sometimes trip number, sometimes route number, depending on mode and case. workaround: create separate route for each trip, when trip number is actually relevant for passenger. adding one enum column per existing column (mandatory, optional, technical). maybe similar to translation.txt? very individual/depends on context -> nothing for the standard? but: operator is possibly the one who knows how trips are displayed on pther passenger facing media etc. 



Process

* good to ensure that extensions are actually used

* clear guidance what is appropriate in GTFS and what is not? tradeoff simplicity-complexity -> more modular?

* confusion with fares/flex specific files/columns: stop\_area, networks... that might be mistaken for sth more generic but are just relevant for fares/flex. but: more convincing to producers/consumers to implement

* versioning? also increases complexity, variants etc (variants of versioning to be considered: target+min version (cf. Android), ...)

* NTFS upstreaming?

