Each edge is represented as a mapping (dictionary) of the following fields:

* **id**: the unique ID for this edge, which contains a SHA-1 hash of the information that makes it unique.
* **uri**: the URI of the assertion being expressed. The **uri** is not necessarily unique, because many edges can bundle together to express the same assertion.
* **rel**: the URI of the predicate (relation) of this assertion.
* **start**: the URI of the first argument of the assertion.
* **end**: the URI of the second argument of the assertion.
* **weight**: the strength with which this edge expresses this assertion. A typical weight is 1, but weights can be higher, lower, or even negative.
* **sources**: the sources that, when combined, say that this assertion should be true (or not true, if the **weight** is negative).
* **license**: a URI representing the Creative Commons license that governs this data. See [[Copying and sharing ConceptNet]].
* **dataset**: a URI representing the dataset, or the batch of data from a particular source that created this edge.
* **context**: the URI of the *context* in which this statement is said to be true.
* **features**: a list of three identifiers for *features*, which are essentially assertions with one of their three components missing. These can be useful in machine learning for inferring missing data.
* **surfaceText**: the original natural language text that expressed this statement. May be *null*, because not every statement was derived from natural language input. The locations of the *start* and *end* concepts will be marked by surrounding them with double brackets. An example of a *surfaceText* is "[\[a cat]] is [\[an animal]]".
