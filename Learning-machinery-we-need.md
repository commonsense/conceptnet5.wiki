### Things we need

* A good way to calculate a large-scale SVD
    * It would be nice to not have to use all the RAM on Cerulean to compute the SVD of ConceptNet, if we could instead break it into manageable pieces and merge them, without losing accuracy.
* A system for aligning word senses (there's a paper by Francesco Pereira on doing this with Wiktionary/WordNet)
* Clustering of related word senses

### Things we now have

* API for finding similarities
    * Now provided using Luminoso's [assoc-space](https://github.com/LuminosoInsight/assoc-space) package

### Things we tried and gave up on

* Locality-sensitive hashing, for finding similarities in sub-linear time
    * It sounded nice, but it turns out that it totally doesn't work at the dimensionality of ConceptNet.
