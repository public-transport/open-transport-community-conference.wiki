**Opentrafficmap**


We had a look at [https://opentrafficmap.org/](https://opentrafficmap.org/)



It is a map and visualization of C-ITS messages. These messages can be send by vehicles or by stationary stations and can contain various information.



OpenTrafficMap shows C-ITS messages if a receiver is nearby. Coverage is currently mostly in Austria and Germany.

Some vehicles publish their current position, speed and status information (e.g. exterior lights).

Intersections typically send out their layout and current signal phase (+ when the phase will next change)



For those of you interested in the data: You can now download them at [https://data.opentrafficmap.org/](https://data.opentrafficmap.org/)



C-ITS Messages can be signed and apparently also encrypted (though has not been observed thus far). For the signature a PKI is used. The EU keeps a trust list (actually multiple trust lists). For some of these trust lists it is very easy to get onto there (an email will suffice).



Discussion on C-ITS PKI: There are different Levels (0 = testing, 1 = pre-production and 2 = production). As well as unsigned, and signed but not in trust list. Most operators either send out unsigned messages, signed messages with Level 0 or with a certificate that is not in the EU trust list. Example for signed messages with certificates that are not part of the trust domain are in Hamburg and a few other German cities (that also use the certificate of Hamburg). 









**SREM**

* [opentrafficconference_citrus.pdf](https://github.com/user-attachments/files/33452156/opentrafficconference_citrus.pdf)
* [C-ITS-Signal-Request-Message.pdf](https://github.com/user-attachments/files/33452504/C-ITS-Signal-Request-Message.pdf)


One of the reasons C-ITS is currently being deployed in cities at such a high rate is that one of the standards (VDV ?, also known as R09) for public transport prioritization is approaching EOL (for some of the frequencies used there).

There are multiple approaches to replacing R09 with C-ITS.

* Signal Request Messages (SREM) = most standard compliant

* Package the R09 payload into a SREM = easier to implement

* Package the R09 payload into a Cooperative Awareness Message (CAM) = easier to implement



Overview of which packages are used where + which PKI Level is used where was shown.











**C-ITS for VRUs**



Project focussing on crash prevention that tries to publish C-ITS warning messages not only via the C-ITS short range (5.9GHz), but also via an app. -> no additional hardware required



System works on detecting road users via 4 cameras, tracking them, and getting their paths. These will be the input for a digital twin that then calculates the position of every road user 2s ahead and tries to predict if there will be a crash. If that is the case, DENM messages are sent out to the participants.



How can we provide messages to users if we want to send them: as few messages as possible; keep the users privacy; be fast enough; ... ?



Current idea: detect the possible crash, decode the UPER encoded C-ITS DENM message to json, so that phones can process it faster. Convert the location of the crash into a quadtree quadrant. Get all of the parents of the quadrant. Publish the JSON C-ITS DENM message on an exchange with the routing key being a list of all the parents (Q1, Q2, Q3, ....), and let the user create their own queue with a binding key that contains one parent (#.Q3.#)



There was also a python package open sourced for decoding and encoding UPER messages to python dictionaries and JSON. It can be found here: [https://gitlab.com/itsvr/c-its\_encoder\_decoder](https://gitlab.com/itsvr/c-its\_encoder\_decoder)

| Component   | Description   |   Avg (ms) |   Min (ms) |   Max (ms) |   Rate (msg/s) |

|-------------|---------------|------------|------------|------------|----------------|

| Encode      | ITS to UPER   |     0.6029 |     0.0394 |     6.8683 |        1658.59 |

| Decode      | UPER to ITS   |     0.5176 |     0.0324 |    33.9498 |        1931.86 |





vehicle units für fahrräder:

[https://media.ccc.de/v/2026-661-wie-lange-ist-noch-grun-ampelphasen-per-wlan-empfangen](https://media.ccc.de/v/2026-661-wie-lange-ist-noch-grun-ampelphasen-per-wlan-empfangen)


https://annuel.framapad.org/p/otcc2026-session-2-3


