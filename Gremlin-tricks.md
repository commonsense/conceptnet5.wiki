### Large-scale graph updates

These can take a while, but not nearly as long as it would take to send the changes through the REST API.

Set the `.normalized` value of all nodes at the end of a *normalized* edge to true:

    g.V.out('normalized').sideEffect{it.normalized = true}

### Run a simple Gremlin query from Python
The query I'll run gets the first 20 edges from the root:

    g.v(0).out[1..20]

Here's how you do it in Python:

    for node in GRAPH.extensions.GremlinPlugin.execute_script(script='g.v(0).out[1..20]'):
        print node

### Get nodes with score > 1

    g.V.filter{it.score > 1}

### PageRank

Probably involves this: https://github.com/tinkerpop/gremlin/wiki/Using-JUNG
