There are two methods for accessing data through the ConceptNet 5.1 API: **lookup** and **search**.
* **Lookup** is for when you know the URI of an object in ConceptNet, and want to see a list of edges that include it.
* **Search** finds a list of edges that match certain criteria.

## Lookup

To look up an object by its URI, go to http://conceptnet5.media.mit.edu/data/5.1 followed by the URI. For example, the concept "toast", with URI **/c/en/toast**, can be found at: http://conceptnet5.media.mit.edu/data/5.1/c/en/toast

You can set the following GET arguments to modify the returned results:

* **limit**=*n*: change the number of results from the default of 50.
* **offset**=*n*: skip the first *n* results.
* **filter**=*core*|*core-assertions*: filter the returned results -- see "Filters" below.

For example, to get the 6th through 10th highest-weight edges for "toast", you could go to: http://conceptnet5.media.mit.edu/data/5.1/c/en/toast?offset=5&limit=5

## Search

## Result format

### Filters
