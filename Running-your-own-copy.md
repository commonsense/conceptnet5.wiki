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