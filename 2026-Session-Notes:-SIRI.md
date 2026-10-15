
Presenters: David and Holger



Start: 2026-10-08 15:00



David \& Holger introduces their topic: The Austrian SIRI Profile. David acknowledged that people don't want another completely different profile. Holger gave a quick introduction to what SIRI is: a European real-time data standard.



Holger asked what the pain points are:

   * Jonas of ÖBB reported that generating IDs from various sources is a pain.
   * Theo said that learning how to build it is hard.
   * Sebastian said that everything being optional is hard.
   * Brede said that railway data is difficult in Norway.
   * There is a problem that documentation is hard to find.
       * Nobody knows that [https://vdvde.github.io/OJP/release/2.0/documentation-tables/siri.html](https://vdvde.github.io/OJP/release/2.0/documentation-tables/siri.html) exists.


Holger \& David want to point to that the Austrian profile has lots of examples that document the use cases.

A draft version that is currently worked on can be found : [here](https://wiki.xatellite.space/s/ca577716-da53-45ab-8e9d-f16b7279f43b)


Which SIRI flavours do people use?



Brede reported that Entur uses SIRI-ET, SX and VM. There is a push to unify on a single profile.



Johann strongly suggested not to use more than ET, SX, VM. Brede confirmed that if you want a departure board, they use OTP in Norway.



Holger asked if old fields will be removed at some stage. Brede said that this is difficult to do right now as the legacy system providers dominate the committee.



David asked if people should publish the quality dashboards. Brede said that this works like that in Norway and Sweden. Johann said that it's a very good idea.



Jonas of ÖBB reported that XML is pain and all the options are difficult to navigate.



A user said that Austrian SIRI data is difficult to download.



David asked about PubSub \& Lite



OTP can use both

   * SIRI Lite (download an XML file via HTTP GET)
   * SIRI PubSub
   * SIRI message queue via Google Cloud
   * SIRI message queue via MQTT


Theo said that this is a scary amount of options.



Thomas Gran said that he's is relaxed about it because the important one is the message format and not so much delivery protocol.



Max said that decoupling the systems is good idea.



https://annuel.framapad.org/p/otcc2026-session-2-1
