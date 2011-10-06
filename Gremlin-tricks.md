### Large-scale graph updates

These can take a while, but not nearly as long as it would take to send the changes through the REST API.

Set the `.normalized` value of all nodes at the end of a *normalized* edge to true:

    g.V.out('normalized').sideEffect{it.normalized = true}

"Trash" all nodes in a dataset, so as to start it over without interference:

    g.V.filter{it.dataset == 'reverb/en'}.sideEffect{it.uri = '/trash'+it.uri}

* This simply adds "/trash" to the beginning of each URI. Actually removing nodes can come later.

### Run a simple Gremlin query from Python
The query I'll run gets the first 20 edges from the root:

    g.v(0).out[1..20]

Here's how you do it in Python:

    for node in GRAPH.extensions.GremlinPlugin.execute_script(script='g.v(0).out[1..20]'):
        print node

### Get nodes with score > 1

    g.V.filter{it.score > 1}

### Spreading activation

This is getting rather complicated:


    Gremlin.defineStep('spread', [Vertex, Pipe], { def threshold ->
      _().sideEffect{nodeWeight = it.score}
      .outE.filter{
        edgeWeight = it.weight;
        edgeWeight > 0
      }
      .inV.sideEffect{
        if (it.activation == null) it.activation = 0;
        it.activation += nodeWeight * edgeWeight;
      }
      .aggregate.filter{
        it.score = it.activation;
        it.activation = 0;
        it.score > threshold
      }
    })
    g.v(0).spread(0.001)
