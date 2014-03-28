## Known bugs in ConceptNet 5.1 (May 1, 2012)

These bugs have all been fixed in ConceptNet 5.2.

* Some disambiguated concepts from DBPedia have spaces in the last segment of their URIs, instead of underscores.
* Different datasets use `/r/ConceptuallyRelatedTo` versus `/r/RelatedTo` as their catch-all relation. `/r/ConceptuallyRelatedTo` is deprecated and should be changed to `/r/RelatedTo`.
* For a while, the source "commons2_reject" was erroneously creating positive edges, and they still show up that way in ConceptNet 5. We should change these all to negative.
 * Fixed in database.