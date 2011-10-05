## URLs

The URL of every node in the API should be a root URL, plus the node's ID.

Rob's already made a video saying the root URL is:

    http://conceptnet.media.mit.edu/data

Of course this is something we'll need to set up when we deploy it onto anemone. (conceptnet.media.mit.edu = anemone.media.mit.edu) Until then it'll probably be more like http://localhost:5000/data or something.

So, for example, the URI /concept/en/dog could be looked up at:

    http://conceptnet.media.mit.edu/data/concept/en/dog

This should work for most of our types. It should be possible to look up a web-concept in our API, even though its representation will be kind of wacky. I think the result will look about like you expect:

    http://conceptnet.media.mit.edu/data/http://dbpedia.org/ontology/VideoGame

## Data you get

A JSON structure containing:

(TODO)