## Tasks for spring 2012
Some of these are big open-ended projects. Some of them are meant to be bite-sized tasks.

Pretty much everything we do is vulnerable to complexity creep. Here's a rule of thumb: if a bite-sized task takes you more than a week, it's probably become too complex to be worth it.

### Graph

* Add convenience methods for exploring the graph from the Python prompt.
* Add a method that iterates over all nodes with a certain prefix, or all edges from nodes with a certain prefix. Break this down into multiple queries, or else the DB might forget about your query before you're done iterating!

### API

* **Term-long project**: find out what people want to use ConceptNet 5 for and make it possible in the API. Keep the API up to date with new features.
* Make it easier for people to set up their own copies of ConceptNet.

### NLP

The basic NLP in ConceptNet 5 has been split into a separate module called [metanl](https://github.com/commonsense/metanl).

We've got `metanl/english.py`. We need some other languages. The neat thing about NLP is that you don't actually have to know the language to be able to get a computer to deal with it.

* **Bite-sized task**: adapt the DBPedia extractor to work with other languages of DBPedia without applying English-specific NLP. This involves making something like the `normalize_topic` function in english.py, but leaving the words mostly unchanged and not using English-specific normalization. Try it out on a data dump of DBPedia in another language.
* **Bite-sized task**: We have the beginning of `metanl/japanese.py`, particularly a class that will call the very useful external tool `mecab` to stem and tag Japanese. But it doesn't have top-level functions like `english.py` does. Write some equivalent functions where you can.
* We have a lot of data in Brazilian Portuguese. We have Brazilians who are interested in ConceptNet 5. Getting some rudimentary Portuguese support would be useful.
* Create something that works for European languages in general
  * Snowball stemmers?
  * Or learn root words from Wiktionary?
  * Combined with new text extractors, this could be a term-long project
* **Term-long project**: handle Arabic. Try to make something that can deal with a range of Arabic usage, ranging from the formal style of dictionaries to the underspecified style people would actually use to communicate.

### Source data

* Extract more data from heuristics over Wikipedia.
* We use a third-party free-text parser called ReVerb to get some information from Wikipedia. They've released a fancy new version. Make it work for us.
  * Filter these statements so that a reasonable number of them are statements we want to keep. Figure out what constitutes a good score coming out of ReVerb and whether we have additional criteria.
  * More complex task: When are ReVerb statements most likely to be useful, in what contexts? Distinguish "Barack Obama is president of the United States (since 2008)", a useful statement, from "Hillary Clinton is president of the United States (in the comic book universe Earth-555)", an actively useless statement.
* Collect data from the multilingual versions of DBPedia, and filter it appropriately.

### Machine learning
All of these are probably long-term projects.

* Large-scale SVD (AnalogySpace), possibly using random projections
  * Can we run a distributed SVD?
* API for finding similarities
* Locality-sensitive hashing, for finding similarities in sub-linear time
  * Rob has taken a stab at this. It might be impossible on our data, or more likely it might require more sophisticated math.
* Aligning word senses, particularly between Wiktionary and WordNet. Some people have made a start on this task. We should try to implement it.
  * Ubiquitous Knowledge Processing Lab: http://akbc.xrce.xerox.com/IMG/pdf/akbc2010_EW_CameraReady-2.pdf
    * Presentation: http://www.ukp.tu-darmstadt.de/fileadmin/user_upload/Group_UKP/people/ChM/2011-11-11_IJCNLP_2011.pdf
  * Pereira?
* Clustering of related word senses into single objects

### Reliability scoring / CORONA
I have an overall vision of how to assign scores called CORONA. Here it is very briefly:

* **The downward step**: Reliability propagate across "justification" edges, from the root to other nodes. Nodes that have better connections to the root are more reliable.
* **The upward step**: Propagate *backwards* across justification edges, to assign credit to good sources and penalize bad ones.

The downward step is crucial. The upward step would be nice to have but we can get by without it for a while.

Right now we have an implementation of the downward step that can be distributed across multiple worker processes (`run_corona.py`). Great! Two problems with it:

* **Bite-size task**: Right now it kind of runs forever. How do you rewrite this so it calculates a correct value for every node and then stops?
* When a single node is updated, how do you propagate to only the nodes that are affected by that change?
* Can we make an upward step out of this same idea? How do you alternate the upward and downward steps so that they converge?
* You can probably expand this into a larger project about distributed computing

### User interaction
* There's some half-finished code for people to provide feedback on assertions.
  * Make it a nice interface.
  * **Bite-sized project**: Make it actually create new justifications.
  * Create a way for people to tell us who they are, to make better justifications. OpenID?
* Allow for more detailed feedback (for example, people should be able to mark statements as erroneous, or interesting, or indicative of parser errors, or relevant to a particular domain)
* Make a random sample of assertions. Make an interface where people can say whether they make sense.