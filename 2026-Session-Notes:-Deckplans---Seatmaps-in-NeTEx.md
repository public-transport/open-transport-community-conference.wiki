
### Intro

- Need for Deckplan Editor by xatellite \& Entur (at OTCC '25)

   * -> [https://gitlab.com/opentrainticketing/deckplan-editor](https://gitlab.com/opentrainticketing/deckplan-editor)
   * -> [https://wiki.xatellite.space/s/ae37136e-0e2d-4988-a6a0-83b2d6901061](https://wiki.xatellite.space/s/ae37136e-0e2d-4988-a6a0-83b2d6901061)
- NeTEx can describe Deckplans, but it is not really used in practice

- Internal Representations by Operators (usually more true to size)

- Passengers need more schematic representation

- NeTEx tldr:

    - Deckplans
       - Decks 
           - DeckSpaces (Area in a Deck)
                - LocatableSpots (Seats, Luggage, but no Table?)
- Proposals to standard committee will follow

   * - Editor will be faster than standard (de-facto standard?) 
   * - Nobody else produces netex-deckplans yet



### Representing Information

- Grid Representation (Semantic) / Exact Representation

   * - How much abstraction to use?
   * - Is it necessary to know exact sizes?
   * - Current Standard is restricted
   * - Corridors? / Size of spaces (e.g. luggage)? / Windows? / Standing Space?
   * - If there is an exact representation, booking interfaces probably want to use that
   * - Exact repr. is probably to detailed for anyone but operators
       * - Depends on how well done the editor is
   * - Grid also meant for assigning seat numbers 
   * - Grid may not be equally spaced?
   * - Accessibility Info, Indoor routing
       * - As OSM (like indoor routing in stations)
   * - Night Trains -> There is some options for beds, but there are new layouts/ideas for beds that may be hard to represent
       * 

Use svg? 

   * - More flexibility
   * - What about NeTEx?
   * - Netex is Rendered into svg
   * 


### Examples of Deckplans and related projects:

- [https://www.vagonweb.cz/](https://www.vagonweb.cz/)

- [https://opener-next.github.io/GapMap/](https://opener-next.github.io/GapMap/) 





### Editors

   * - Deckplans often? exist as images / blueprints?
       * -Transform them into a more accessible/readable format? (with defined elements?)
       * -Baseline could be done with AI or crowdsource. Not that exact, but valuable first step
   * - Feedback from users important
   * - Tools for fast editing, like CAD?/Figma? (mass edit, components, select/copy/duplicate)
   * - Constraints / Validation on Accessibility, Regulations?




### Future

Chicken/Egg Problem

How to connect Schedules to VehicleTypes->Vehicles->Deckplans? (GTFS -> no, SIRI -> yes, but not used)

European Vehicle Registry includes Deckplans 


https://annuel.framapad.org/p/otcc2026-session-5-1



