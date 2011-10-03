### Set the `.normalized` value of all nodes at the end of a *normalized* edge to true

    g.V.out('normalized').sideEffect{it.normalized = true}

### Run a simple Gremlin query from Python
The query I'll run gets the first 20 edges from the root:

    g.v(0).out[1..20]

Here's how you do it in Python:

    for node in GRAPH.extensions.GremlinPlugin.execute_script(script='g.v(0).out[1..20]'):
        print node