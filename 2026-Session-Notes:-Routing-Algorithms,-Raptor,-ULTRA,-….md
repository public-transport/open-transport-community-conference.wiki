
# MC routing

OTP:

contraction hierarchies controversial

a lot of customizable parameters, which makes contraction hierarchies complicated



suggestion: bucket contraction hierarchies

makes sense for one-to-many for exit/egress, does not solve the mode switching that MOTIS encounters



MOTIS:

street routing slowest part, so contraction hierarchies also considered

dynamic contraction hierarchies that can be adjusted

main issue: preimposed / exit-egress transit can also contain shared modes that have to be considered, MOTIS currently does one dijsktra pass that switches modes as required

=> not obvious how to do that with contraction hierarchies



OTP

hyperraptor:

when optimizing, consider the things that change frequently and the things that change infrequently (e.g. stop positions, vehicle timings)



GPU is more interesting than hyperraptor to OTP

OTP currently only scales to single country (e.g. norway)



Suggestion: is street routing the issue?

=> Benchmark by OTP team: 90% of compute spent on transit, 10% on street routing

OTP always does MC (departure, arrival, #transfers, generalized costs (walking speed, stairs, etc.), slack on generalized cost)

All routes get grouped into bags, similar journeys compete and are eliminated, different journeys get slack => this provides more variety in the results (e.g. railways vs bus, both should be presented to the user, even if one is worse)



MOTIS is thinking about reintroducing MC routing (was already there, was removed a few years ago)

Current idea: use restricted pareto sets (idea from KIT)

Restricted pareto sets eliminate "weird" routes, e.g 1h more travel time for 1min less of walking

=> create an anchor journey, then introduce a slack and prune all trips that are outside of the slack of the anchor journey (e.g. travel time, #transfers)

Can be used for pruning during the search



OTP already does this pruning for the #transfers



With good pruning, MC can take a lot less time



MOTIS now does PING-PONG

This works well for "hourglass connections": two big cities (which have lots of transfer options) and limited transit in between.

PING-PONG reduces the amount of work needed compared to range-raptor



OTP used to do this but dropped it, because of not using the heuristic



For MOTIS, it was already faster without heuristics, but it makes things more difficult for MC routing.



# GPU routing

MOTIS has GPU routing since ~1M

~30x reduced latency, 5-10x throughput

Routing is memory-bandwidth bound => parallelization to utilize the memory bandwidth

waiting in parallel is important on the GPU

Don't do it like in the paper (process all routes in parallel)

Instead: look up the earliest trip for each route at the marked stops (=> do this in parallel)

then go through the routes and process all stops in parallel

problem: you have to know the earliest trip at later stops

WARP parallelism: ask the neighbor about their earliest arrival

each lane can quickly update the earliest trip that it can arrive with and update the arrival time

doing this creates a lot of parallelism which utilizes the bandwidth well, which makes queries very faster



Q: how to do MC?

Run B query on GPU, run MC query on CPU

This works because the B query pruning speeds up the MC query a lot

MC is technically also possible on GPU, but amount of labels is not known beforehand, so memory usage is not known and can run out on GPU

Rely on restrictions with low cardinality so label count stays low -> a lot of things can be done with binary labels, biggest problem is walking time, since that is high-cardinality

Problem this solves in transitious: switch between bus and rail -> penalty on mode switches (5-7 different classes, low cardinality)



Q: Look up the next fastest, then do query, does this use a lot of memory?

Answer: yes, it does, but it is worth into

Q: was the method of the paper tried?

Yes, but was slow



Atomic updates are relevant, limited to 64 bits on GPU



GPU paralellism: compute in parallel is not possible, but waiting in parallel is => multiple queries can be run at the same time, utilizing the memory latency





# ULTRA

Q: ULTRA?

MOTIS has not tried it, long preprocessing, not feasible for transitious

Q: What is ULTRA?

Its a preprocessing technique that allows for unlimited transfers, so no bounds on transfer times is needed, which is better because the transfer time limit can hide some optimal journeys

Idea what to do instead: Just connect the 10-15 closest stations irrespective of transfer time, this might give similar results to ULTRA:

On the country side, it might make sense to walk 1 hour to another bus stop if there are not a lot of stops around, in a city with a lot of stations that almost never makes sense



OTP already does this: Compute shortest path to all routes from all stops up to a certain number of stops

Idea: do this based on modes: you wouldn't walk 30 mins for a bus, but you might for a boat or train



Idea from ULTRA: calculate shortest transfer between routes

This is an issue with real-time though

OTP already has some RT problems: It does not generate transfers for stops that have no scheduled service

Partial solution: generate transfers in RT



Example from practial experience:

In rural Finland, people accept >1h access time to the station by taking the snowmobile, but increasing walking time limits to e.g. 2h kills performance in cities, e.g. Helsinki



Optimized transfers:

E.g. Later transfers are more likely to be affected by delay, so post-processing optimizes the transfers afterwards



Q: Should the transfer calculations be done by the router or should they be included in the schedule?

Some feeds do that, but transitious needs to do inter-feed transfers



Entur advises agencies to not do it.

Merging multiple feeds then adds a lot of transfers anyways, and it leads to complexity deciding in what to keep / discard



Can be seldomly used to agument transfers with useful ones



Conclusion: the computer should do the work of generating the transfers, not humans



Political problem: Minimal connection times from TEL-TSI/MDMS/SDBTR



NeTEx: new mechanism for splitting coupled trains, which was not possible before

Q: How does it work in MOTIS? OTP does stay-seated transfers within the algorithm as a special case

for stay-seated transfers, MOTIS builds a connection for all possibilities, this keeps the routing algorithm clean

Problem with this: Realtime is a bit harder since all trips need to be updated

Benchmarking: stay-seated transfers in the algorithm itself slows it down, so stay-seated transfers are handled beforehand


https://annuel.framapad.org/p/otcc2026-session-1-4
