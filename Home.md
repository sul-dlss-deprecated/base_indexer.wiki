base_indexer_engine is a rails engine responsible for indexing the public accessible digital items at Stanford University Digital Library to its public interface applications such as Searchworks and Revs. 

![Code Diagram](https://raw.githubusercontent.com/sul-dlss/base_indexer_engine/master/code_diagram.png)

The application will be divided into three parts, discover_indexer gem, base_indexer_engine, and the rails app that will consume both of them.

# discover_indexer gem: it has the core functionality that indexing purl public xml into SOLR core. These functionalities are:
## Reader: two classes to read Purl public xml into PurlxmlModel and to read Mods xml into StanfordMods recrod.
## Map: it performs basic mapping between the input xml to solr doc hash. It provides basic mapping schema in IndexMapper
## Write: it writes the solr doc hash into one or more SOLR core.