### Set the `.normalized` value of all nodes at the end of a *normalized* edge to true

    g.V.out('normalized').sideEffect{it.normalized = true}