ConceptNet 5 is conceptually represented as a **hypergraph**. Its assertions can be
seen as edges that connect its nodes, which are concepts (words and phrases),
via predicates that are also nodes.  These assertions, however, can be
*justified* by other assertions, knowledge sources, or processes. The
predicates that label them can be one of a set of interlingual relations, such
as *IsA* or *UsedFor*, or they can be automatically-extracted relations
that are specific to a language, such as *is known for* or *is on*. The
values of the predicates -- referred to hereafter as the *relation* of each
assertion -- are represented using concept nodes as well.

An edge in ConceptNet 5 is an *instance* of an assertion, as learned from some knowledge source. The same assertion might be represented by a large bundle of edges, when we learn it in many different ways; these all have the same assertion ID, along with algorithmically-generated unique edge IDs that we can use to deduplicate data later. 

The sources that justify each assertion form a disjunction of conjunctions. Each edge -- that is, each instance -- indicates a conjunction of sources that produced that edge, while the bundle of edges making up an assertion represents the disjunction of all those conjunctions. Each conjunction comes with a positive or negative *score*, a weight that it assigns to that edge. The more positive the weight, the more solidly we can conclude from these sources that the assertion is true; a negative weight means we should conclude from these sources that the assertion is *not* true.

As in previous versions of ConceptNet, an assertion that receives a negative weight is not an assertion whose negation is true. It may in fact be a nonsensical or irrelevant assertion. To represent a true negative statement, such as "Pigs cannot fly", ConceptNet 5 uses negated relations such as  **/r/NotCapableOf**.

Conjunctions are necessary to assign credit appropriately to the multi-part processes that create many assertions. For example, an OMCS sentence may be typed in by a human contributor and then interpreted by a parser, and we want the ability to examine the collected data and determine whether the human is a reliable data source as well as whether the parser is. As another example, relations mined from Wikipedia using ReVerb depend on both the reliability of Wikipedia and of ReVerb.
