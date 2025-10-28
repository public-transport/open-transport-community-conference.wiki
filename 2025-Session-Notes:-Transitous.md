The question of the pronunciation was settled once and for all.



Robin doing a presentation on what Transitous does, followed by a Q\&A session



How are different data sets integrated?

- stop ids are largely ignored, it's all based on coordinates, which solves the problem of mismatching stop ids between different feeds

- sanity filtering on unreasonably fast connections, which weeds out wrong coordinates



Increase usage?

- Focus of the Transitous team is improving quality and coverage, usage happens separately



Stability of trip ids?

- entirely depends on the data producers, can change daily

- MOTIS could potentially create its own unique trip identifiers (not implemented yet)



Is there a list of missing feeds?

- not in general, as we don't know what the complete picture looks like

- check the Transitous map on what's there, compare to e.g. what Google has



Using non-GTFS feeds?

- there are a few converted feeds, but the vast majority is GTFS

- NeTEx is tricky due to its different profiles

- Siri is supported for realtime feeds



Error handling

- outdated GTFS feeds are still used if there's nothing better but a warning is shown

- Github issues and CI failures for failed validations/import

- monitoring in MOTIS



Train classification

- GTFS has only one category, extended route types are also supported

- MOTIS Lua import scripts allow to transform that

- SCNF feed broken beyond repair though



How to do quality/performance benchmarks?

- Quality of the results

- Completeness of the result

- Hard to compare between different routers as they tend to optimize for different criteria

- Rough comparisons might work though, similar length/number of transfers/frequency of connections/etc

- Practical limitations of querying Google and scaling OTP 



Data challenges:

- combining aggregate feeds and higher quality subsets

- international railway cut of at borders

- will only work with merging overlapping data, which is hard and error prone

- combining split up international trains are practical impossible to merge, currently no manual override for this possible, and changing identifiers make that even harder



Transitous integration 

- on the OSM website?

- in OSMAnd?

- Cardinal Maps (wip)

- Cartes.app as a full Google Maps replacement


[Node pad](https://annuel.framapad.org/p/otcc2025-2-2?lang=en)