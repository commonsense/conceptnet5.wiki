The ConceptNet 5 server comes in three pieces: the main index in Apache Solr, a REST API that's served from Python, and a Web interface on top of that API.

## Setting up the index

Our Solr environment is packaged up at:

http://conceptnet5.media.mit.edu/downloads/20120501/conceptnet5-solr-config.tar.gz

You should be able to unpack that and run "java -jar start.jar" to get
a server, and then use the included "import-solr-json.sh" to load the
ConceptNet 5 data that you download separately:

http://conceptnet5.media.mit.edu/downloads/current/conceptnet5.1b-20120501-solr-json.tar.bz2

NOTE: if you do this with all the files in our current Solr data
download at once, you're likely to get an index that doesn't fit in
memory and spends an unreasonable amount of time swapping to disk. We
currently run it in two shards, with the core on one server, and the
ShareAlike data (DBPedia and Wiktionary) on a different one. Both of
them are m1.large instances on Amazon EC2.

## Running the API server
This is where you need the conceptnet5 Python code, so begin by checking out the Git repository at https://github.com/commonsense/conceptnet5.

The REST API is in `conceptnet5/conceptnet_api.wsgi`. This can be run using a Python WSGI server or Apache's mod_wsgi. An example of running it in Gunicorn is included in `gunicorn.sh`.

## Running the Web interface

This is also a WSGI file, in `conceptnet5/web_interface/conceptnet_web.wsgi`. You run it the same way as the API server, just pointing it to that .wsgi file instead.
