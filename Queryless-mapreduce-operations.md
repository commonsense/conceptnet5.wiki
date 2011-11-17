The map-reduce operations that compute reliability scores over the graph, at the moment, are very slow, perhaps because each output requires a separate query. They also seem to require MongoDB operations that are not strictly necessary, given that they're mostly intermediate steps that don't need to be stored.

Is it possible to make this into a simpler operation, independent of the database, that we can map-reduce using Disco?

* Pre-process the data:
    * Map:
        * if it's a node, `<URI> => ('Node', score)`
        * if it's an edge, `<startURI> => ('edge', type, endURI, score)`
        * Also emit that as a node: `<endURI> => ('Node', score)`
        * Score is 0 unless the start is the root node, in which case it's 1

* Aggregate weight at each node, leaving edges alone:
    * Reduce: 
        * For each node:
            * If it's a conjunction, combine weights using parallel reduce
            * Otherwise, use the sum
            * Output `<URI> => ('Node', score)`
        * For each edge:
            * Output the edge as-is

* Spreading activation:
    * Reduce:
        * Split an iterator. Queue until you get the node score. Store it and output `<URI> => ('Node', 0)`.
        * For each edge:
            * Output that edge with the node score as its new score.
            * Output `<endURI> => ('Node', score)`.
