We use MongoDB's MapReduce operations to calculate scores for our nodes and edges. Each MapReduce output comes with a single index, on `_id`. Adding any other indices is an extremely time- and memory-consuming operation, but we need indexes to be able to look up the scored edges surrounding each node.

So let's borrow a weird idea from CouchDB: we'll make all our queries into range queries on the single index `_id`, by repeating edges with multiple IDs and having the IDs lexicographically sort themselves into the order we want.

We'll use spaces to separate the parts of each ID, because spaces can't appear in URIs.

## Index A

This indexes all the edges adjacent to a given node. Its keys begin with the character "A". "Ain" indexes incoming edges, and "Aout" indexes outgoing edges.

*scoreCode* is a string representation of the score of the *non*-indexed node (see "Score codes" below). For example, if we're indexing edges adjacent to the start node, they'll be sorted according to the score of the end node.

    Aout <startURI> <scoreCode(end)> <type> <endURI>
    Ain <endURI> <scoreCode(start)> <type> <startURI>

## Index B

Index B indexes the edges adjacent to each node separately for each edge type. "Bin" indexes incoming edges, and "Bout" indexes outgoing edges.

    Bout <type> <startURI> <scoreCode(end)> <endURI>
    Bin <type> <endURI> <scoreCode(start)> <startURI>

## Score codes

A score code is a string representation of a floating-point number, designed so that sorting the score codes in ascending order will sort the numbers in descending order.

(Working on the spec.)