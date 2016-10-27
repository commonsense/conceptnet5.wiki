Here are answers to some frequently-asked questions, updated for ConceptNet 5.5.

# The basics

## What is ConceptNet?

ConceptNet is a knowledge graph of things people know and computers should know, expressed in various natural languages. See the [main page](http://www.conceptnet.io/) for more details.

## Is ConceptNet an AI? Can I talk to it?

ConceptNet is a resource. You can use it as part of making an AI that understands the meanings of words people use.

ConceptNet is not itself a chatbot. Some chatbot systems have used ConceptNet as a resource, but this is not a primary use case that ConceptNet is designed for.

## How can I see what ConceptNet knows?

You can browse the knowledge graph at http://www.conceptnet.io/.

## How do I use ConceptNet in my own code?

We recommend starting with the Web [[API]]. If you need a greater flow of information than the Web API provides, then consider [[downloading]] the data.

# Knowledge representation

## How many statements (edges) are there in ConceptNet?

Approximately 28 million.

## Does ConceptNet use logical predicates?

No. Its representation is words and phrases of natural language, and relations between them. Natural language can be vague, illogical, and incredibly useful.

## ConceptNet is missing facts.

This will always be true. We use machine-learning techniques, including word embeddings, to learn generalizable things from ConceptNet despite the incompleteness of the knowledge it contains.

## ConceptNet contains false information.

There will probably always be isolated mistakes or falsehoods in ConceptNet. Our data sources and our processes are not perfect. Machine learning can be relatively robust against errors, as long as the errors are not systematic.

If you've identified a *systematic* source of errors in ConceptNet, that is more important. It would probably improve ConceptNet to get rid of it. In that case, please go to the 'Issues' tab and describe it in an issue report.

## What are the relations represented in ConceptNet? What do they mean?

See the table on the [[Relations]] page of this wiki.

## Where do the edge weights in ConceptNet come from?

Made-up numbers that are programmed into the [reader](https://github.com/commonsense/conceptnet5/tree/master/conceptnet5/readers) modules that import various sources of knowledge. These weights represent a rough heuristic of which statements you should trust more than other statements.

## Can I add new information to ConceptNet?

During the golden age of crowdsourcing (the decade of the 2000s), ConceptNet accepted direct contributions of knowledge. This was a great start, but now the opportunities for improving ConceptNet have changed, and we are content to leave crowdsourcing to the organizations that are really good at it, like the Wikimedia Foundation.

If you contribute to [Wiktionary](https://en.wiktionary.org/) and follow their guidelines, the information you contribute will eventually be represented in ConceptNet.

## What I mean is, can I make my own version of ConceptNet that includes information that I need in my domain?

Well, you can reproduce ConceptNet's build process using [[Docker]] and change the code to import a new source of data. This may or may not accomplish what you want.

What ConceptNet is designed for is representing general knowledge. Making a useful domain-specific semantic model is a rather different process, in our experience. The software we built up to make this possible eventually became our company, [Luminoso](http://www.luminoso.com), which provides software as a service that creates domain-specific semantic models, bootstrapped using ConceptNet.

# Technologies

## What kind of database does ConceptNet use?

We've tried a lot of them. Currently PostgreSQL.

## Why not a graph database? Why not [insert new database name here]?

Probably one of the following reasons:

- [ ] It isn't as efficient as PostgreSQL
- [ ] It doesn't actually work as advertised
- [ ] It is no longer maintained
- [ ] It doesn't provide a documented workflow for importing a medium-sized graph such as ConceptNet
- [ ] It takes more than a day to import a medium-sized graph such as ConceptNet
- [ ] It inflates the size of the data it stores by a factor of more than 10
- [ ] It assumes every user has access to and wants to use a distributed computing cluster
- [ ] It doesn't run well inside a container
- [ ] It's not free software
- [ ] It has an unacceptable restriction on it that would prevent people from reusing ConceptNet, such as the GPL or "academic use only"

If you think you know of a database that doesn't fail one of these criteria, I'd still be interested to hear about it.

## Is ConceptNet "big data"?

It fits on a hard disk, so no. It's *enough* data for many purposes. But text is small.

If you have textual knowledge that actually requires distributed computation, you work at a company that does Web search.

## Can ConceptNet be queried using SPARQL?

Heck no. SPARQL is computationally infeasible. A SPARQL endpoint is a denial-of-service attack. Similar projects that use SPARQL have unacceptable latency and go down whenever anyone starts using them in earnest.

The way to query ConceptNet is using a rather straightforward REST API, described on the [[API]] page. If you need to make a form of query that this API doesn't support, open an issue and we'll look into supporting it.