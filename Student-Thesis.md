This page contains ideas for students thesis.
There is no strcit Bachelor and Master thesis category, although not all topics are suitable for both variants in the form described below.

## Python RDF Library
[Resource Description Framework](https://www.w3.org/RDF/) (RDF) is a standard data model.
RDF model can be stored in number of formats including [Turtle](https://www.w3.org/TR/turtle/), [Json-LD](https://json-ld.org/spec/latest/json-ld-rdf/), [Trig](https://www.w3.org/TR/trig/) or [N-Quads](https://www.w3.org/TR/n-quads/).
As RDF becomes more widespread more and more data are available in one of the RDF data formats.
This makes it an interesting data source for developers and data scientists.

A common issue is a size, where a single RDF file can have up to several gigabytes without any problem.
For example, a Wikidata [entity dump](https://dumps.wikimedia.org/wikidatawiki/entities/) have over 80GB compressed. 
Another issue is that many libraries, e.g. [rdflib](https://github.com/RDFLib/rdflib), try to load all the data into the main memory at once. A possible solution is to use non-Python tools with Python bindings like [Raptor](http://librdf.org/raptor/) with [Redland](http://librdf.org/bindings/). 

The aim is to design and implement a library that would provide Python developers easy access to the RDF data stored in selected formats. The library may provide event-based API (similar to [use of SAX](https://docs.oracle.com/javase/tutorial/jaxp/sax/parsing.html) API) or some higher-level access after indexing the file. The library must be able to handle large RDF files.

## Graph-based molecular similarity
[Molecular similarity](http://infochim.u-strasbg.fr/CS3_2014/Slides/CS3_2014_Willett.pdf) is one of the cornerstones of chemical-informatics and as such is heavily used in the drug discovery process. Molecular fingerprints are a state-of-the-art method of molecular similarity. The molecular fingerprints consider a molecule to be a graph and represent it using sub-graphs. The sub-graphs are hashed into a bitstring creating the final fingerprint representation. However, such representation is [hard to interpret](10.2174/1386207318666150305151420) by the domain expert. In addition, molecular fingerprints may [fail to capture](https://doi.org/10.1016/j.yrtph.2018.11.002) the significance of small changes in the molecule structure. A possible solution is to use a list of changes in reference to a known active molecule. Multiple lists may be aggregated and used to represent active molecules. On top of that, we can build a statistical model to examine the importance and meaning of the changes. By doing so we would effectively create a (quantitative) structure-activity relationship like-model, that can be used to explain the molecular similarity of active molecules. 

The aim is to design and implement a web-based application, that would allow a user to create and analyze the above-described similarity model.

## Visualisation of similarity search
Similarity search is a simple search method with a wide range of applications in many domains. For example, in chemical-informatics drug candidates may be found using so-called molecular fingerprints and similarity search. The whole process can be seen as a similarity query into a molecular database. For each molecule in the database, we compute a score as an aggregation of similarities to all query molecules. Some of the most commonly used aggregation methods are maximum, minimum and average. The ordered list of molecules by score is the response to the similarity query. 

This approach allows us to easily answer a question, why a given molecule is in a certain position. However, we as authors of the similarity function we may be interested in another question: what needs to change in order to change the position of the molecule.  The changes may include a change in the query, molecule database or a similarity method.

The aim is to design and implement a web-based application, that would allow a user to visualise results of similarity search and allow them to get answers to above-mentioned questions.


