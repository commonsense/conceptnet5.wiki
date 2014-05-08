## Decisions to be made for ConceptNet 5.3

### Indexing system

We distribute ConceptNet in JSON format, but that doesn't answer the question of how you find things in it efficiently. For that, we currently use Solr, but are considering a replacement.

#### Proposal 1: Whoosh

Whoosh is a pure-Python text indexing system, comparable to Lucene (the indexing system used by Solr).

Switching to Whoosh may save us the operational complexity that Solr is currently giving us, and provide a way to efficiently search ConceptNet from within Python. It would enable the fuzzy matching and text transformations that improve search recall. However, it would decrease the efficiency of search overall, compared to Solr.

#### Proposal 2: SQLite

SQLite is a database for the local disk. It's widely used and Python has built-in support for it.

If we use SQLite, our goal would emphatically *not* be to build up a SQL representation of all of ConceptNet. The goal would be to make one or two tables that map search terms to ConceptNet's concepts and assertions.

ConceptNet has avoided SQL-based representations for several versions, because of the massive SQL-induced wedges that ConceptNet 4's build process could get into. However, a "light" use of SQLite may be exactly what we need for indexing.

We would not need to worry about write contention -- the biggest problem with SQLite in practice -- because the ConceptNet index would be write-once, read-many.

#### Proposal 3: Solr (status quo)

Solr is a powerful Java server for retrieving and ranking full-text search results.

It's what we currently use for ConceptNet, after having abandoned some other solutions. One particular advantage is its simple sharding: the Solr index can be replicated across multiple servers, and the main Solr server will ask all replicas and merge the results. We currently use this to do rolling upgrades of ConceptNet, by updating one shard at a time.

Solr is hard to maintain -- it sometimes starts swapping and grinds to a halt for no apparent reason -- and relatively hard for Python programmers to set up themselves. It has a de facto dependency on the closed-source Oracle JRE (OpenJDK doesn't cut it). It provides an API that is a bit mismatched with ConceptNet, and is unsafe to expose over the Internet anyway; we have to write our own API that's a wrapper around it.

### Word senses

#### Proposal 1: Change word sense labels to distinguish which dataset they come from

It's possible that we should add another segment to word senses, indicating what source the word sense came from, because different sources divide things into word senses differently.

For example, these two concepts:

    /c/en/country/n/an_area_outside_of_cities_and_towns
    /c/en/country/n/the_country,_rural_area,_as_opposed_to_the_town_or_city

could be re-labeled as

    /c/en/country/n/wordnet/an_area_outside_of_cities_and_towns
    /c/en/country/n/wiktionary/en/the_country,_rural_area,_as_opposed_to_the_town_or_city

And this would give us a schema in which to add:

    /c/en/country/n/wiktionary/de/3

because the German Wiktionary gives its word senses numbers, instead of names. If we integrate Umbel/OpenCyc, then this might also give us the sense

    /c/en/country/n/umbel/rural_area

The interesting thing about these word senses is that they *should* all be the same sense. They all mean the same thing, but they come from different resources that aren't aligned with each other. This is a target for machine learning; we'd like to identify, from their glosses and links, which word senses should be merged. In general, we'd want to prefer merging senses from different resources over merging senses from the same resource (that resource presumably distinguished them for a reason).

#### Proposal 2: keep word senses as they are

It may be awkward to have dataset names baked into the concept names, when edges are already labeled with their dataset (with a clearer representation). We could keep the same representation of word senses, in which case the senses described above would look something like this:

    /c/en/country/n/an_area_outside_of_cities_and_towns
    /c/en/country/n/the_country,_rural_area,_as_opposed_to_the_town_or_city
    /c/en/country/n/gegend,_gebiet,_landstrich
    /c/en/country/n/rural_area

In this case we keep the word sense representations in their unmarked natural language form. We extract a natural language form for the German Wiktionary sense ("Gegend, Gebiet, Landstrich") from the definition that goes with word sense 3. 

It might look strange to name an English word sense in German, but we already have some word senses of non-English words named in English.

When using machine learning to reason about different word senses, then, we would look at the auxiliary information of which datasets contain edges for which concepts. For example, `/c/en/country/n/an_area_outside_of_cities_and_towns` would only appear in `/d/wordnet/3`, while `/c/en/country/n/gegend,_gebiet,_landstrich` would only appear in `/d/wiktionary/de/en`.
