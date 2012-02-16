**This is for historical interest only.** This was an elaborate workaround to a fundamental limitation of MapReduce, but it didn't really solve the problem.


***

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

An operation that accomplishes this is:

- **To encode**: convert the score to an IEEE float. Take its 2's complement. Convert to hexadecimal.
- **To decode**: Convert to binary. Take the 2's complement. Read as an IEEE float.

For example:

    Decimal     IEEE hex       Complement
    3.5         0x40600000     0xbf9fffff
    3.14159...  0x40490fdb     0xbfb6f024
    0           0x00000000     0xffffffff

When we sort by the complement, 3.5 will sort before *pi*, which will sort before 0.

Note that this only sorts correctly when negative scores are not allowed (or clipped to zero). The codes will always start with a digit 8 through f.

Only the hex digits are used as the score code, so an edge with a score of *pi* would get a scoreCode of `bfb6f024`.