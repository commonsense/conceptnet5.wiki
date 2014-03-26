### ConceptNet is not RDF

I have sometimes been asked, given that ConceptNet is fundamentally a graph, why it isn't published in an RDF-based format. RDF is a very general representation of graph data, and yet it doesn't quite cover the information that ConceptNet needs to convey.

Much of the information in ConceptNet is expressed as properties of its edges. In RDF, edges simply exist; they don't have properties. Additionally, all edges in RDF have to be considered incontrovertibly true, regardless of what source they came from, because they don't preserve any information about their sources.

If you want to be able to talk *about* an edge, you need to *reify* it by turning it into a node and connecting it with a different kind of edge.

This representation of ConceptNet would be difficult to create and even more difficult to work with. Instead, representing the edges of ConceptNet as JSON structures (see [[JSON streams]]) makes the information in it easily accessible in a variety of programming languages.

### ConceptNet is Linked Data

Even though ConceptNet itself is not in an RDF-based format, it is still compatible with the broader vision of the Semantic Web.

There is a lot of useful data in the world that does not use RDF as its representation. Much of the Semantic Web community has shifted its focus away from particular standards such as RDF and OWL, and now focuses on a broader ecosystem of "Linked Data".

The Linked Data view is that datasets should be represented in a convenient, accessible form, which might be different from one dataset to another, and that we should strive to build useful connections between pairs of datasets that have overlapping information. This is an important part of how ConceptNet works as well.

### Linked Data mappings distributed with ConceptNet

Some of the resources that ConceptNet is built from, including WordNet and DBPedia, already have URLs as Semantic Web resources. The nodes of ConceptNet can also be represented as resources with URLs. Therefore, ConceptNet distributes files that link ConceptNet nodes with their corresponding resources in other datasets. For example:

```
<http://purl.org/vocabularies/princeton/wn30/synset-attribution-noun-2> <http://www.w3.org/2000/01/rdf-schema#seeAlso> <http://conceptnet5.media.mit.edu/data/5.2/c/en/attribution/n/assigning_to_a_cause_or_source> .
<http://purl.org/vocabularies/princeton/wn30/synset-attributable-adjective-1> <http://www.w3.org/2000/01/rdf-schema#seeAlso> <http://conceptnet5.media.mit.edu/data/5.2/c/en/attributable/a/capable_of_being_attributed> .
<http://purl.org/vocabularies/princeton/wn30/synset-unattributable-adjective-1> <http://www.w3.org/2000/01/rdf-schema#seeAlso> <http://conceptnet5.media.mit.edu/data/5.2/c/en/unattributable/a/not_attributable> .
```

These files appear in the `data/sw_map` directory during the build process. They are represented in N-Triples format, which *is* a simple RDF-based format. (A simple parser and writer for it is found in the `conceptnet5.semantic_web` module.)

The relation that connects external resources and ConceptNet nodes is the `rdf-schema#seeAlso` relation. I looked into using more specific relations, such as `owl#sameAs`, but this would incorrectly imply that the mapping is an equivalence relation.

Mappings between datasets of different granularities aren't equivalence relations, because they aren't transitive. In the end, I chose `rdf-schema#seeAlso` as a broadly applicable way to link resources that comes with no implications about equivalence.
