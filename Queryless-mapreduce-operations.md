The map-reduce operations that compute reliability scores over the graph, at the moment, are very slow, perhaps because each output requires a separate query. They also seem to require MongoDB operations that are not strictly necessary, given that they're mostly intermediate steps that don't need to be stored.

Is it possible to make this into a simpler operation, independent of the database, that we can map-reduce using <s>Disco</s> [reductio](http://github.com/rspeer/reductio)?

* Pre-process the data:
    * Map:
        * if it's a node, `<URI> => ('Node', score)`
        * if it's an edge, `<startURI> => ('edge', type, endURI, score)`
        * Score is 0 unless the start is the root node, in which case it's 1

* Aggregate weight at each node, leaving edges alone:
    * Map:
        * For each node:
            * Output `<URI> => ('Node', score)`.
        * For each edge:
            * Output `<endURI> => ('Node', score)`.
            * Output the edge: `<startURI> => ('edge', type, endURI, score)`.
    * Reduce: 
        * For each node:
            * If it's a conjunction, combine weights using parallel reduce
            * Otherwise, use the sum
            * Output `<URI> => ('Node', score)`
        * For each edge:
            * Output the edge as-is

* Spreading activation:
    * Sort = true
    * Reduce:
        * Assert that the node score comes first. Store it and output `<URI> => ('Node', score)`.
        * For each edge:
            * Output that edge with the node score as its new score.
