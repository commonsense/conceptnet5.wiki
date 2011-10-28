##The Node Request

The current REST API allows a single basic type of request, the Node request. This type of request will return information about the node which is being queried, or about nodes related to that node in some way. This type of request is formated as follows:

`http://conceptnet5.media.mit.edu/data/{uri goes here}?{properties go here}`

An example of a valid url is:

`http://conceptnet5.media.mit.edu/data/concept/en/watermelon?get=incoming_assertions&max_score=10000`

There are currently three properties which can be utilized:

* "get"
This property can be used to indicate a specific type of desired information. There are currently eight valid get parameter values: 

    * 'properties'
    * 'incoming_edges'
    * 'outgoing_edges'
    * 'incoming_assertions'
    * 'word_senses'
    * 'word_sense_of'
    * 'normalized'
    * 'normalized_of'. 

    Each get value is somewhat self explanatory, except perhaps for 'word_sense_of' and 'normalized_of'. These value return the nodes which point to the current node as their normalized value, or that point to the current node as one of their word senses. Giving no 'get' request will yield every category of data on a node.

* "rpp" - The number of results returned per page (results per page). This can be used if less than 50 results are wanted, and it will reduce response time. This value is an integer, and is limited to between 0 and 100. The default value is 50.

* "max_score" - The maximum score of any node that should be returned by a given query. Most queries are sorted in descending order by score. This value is a float, and is limited between 0 and None (meaning no upper bound). The default value is None. The value of max_score will be ignored when more than 1 category of information is being returned.
