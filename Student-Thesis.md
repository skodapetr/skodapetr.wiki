This page contains ideas for students thesis.
There is no Bachelor and Master thesis category, although not all topics are suitable for both variants in the form described below.

## Python RDF Library
[Resource Description Framework](https://www.w3.org/RDF/) (RDF) is a standard data model.
RDF model can be stored in number of formats including [Turtle](https://www.w3.org/TR/turtle/), [Json-LD](https://json-ld.org/spec/latest/json-ld-rdf/), [Trig](https://www.w3.org/TR/trig/) or [N-Quads](https://www.w3.org/TR/n-quads/).
As RDF becomes more widespread more and more data are available in one of the RDF data formats.
This makes it an interesting data source for developers and data scientists.

A common issue is a size, where a single RDF file can have up to several gigabytes without any problem.
For example, a Wikidata [entity dump](https://dumps.wikimedia.org/wikidatawiki/entities/) have over 80GB compressed. 
Another issue is that many libraries, e.g. [rdflib](https://github.com/RDFLib/rdflib), try to load all the data into the main memory at once. A possible solution is to use non-Python tools with Python bindings like [Raptor](http://librdf.org/raptor/) with [Redland](http://librdf.org/bindings/). 

The aim is to design and implement a library that would provide Python developers easy access to the RDF data stored in selected formats. The library may provide event-based API (similar to [use of SAX](https://docs.oracle.com/javase/tutorial/jaxp/sax/parsing.html) API) or some higher-level access after indexing the file. The library must be able to handle large RDF files.







