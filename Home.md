base_indexer_engine is a rails engine responsible for indexing the public accessible digital items at Stanford University Digital Library to its public interface applications such as Searchworks and Revs. 

![Code Diagram](https://raw.githubusercontent.com/sul-dlss/base_indexer_engine/master/code_diagram.png)

The application will be divided into three parts, discover_indexer gem, base_indexer_engine, and the rails app that will consume both of them.

* **discover_indexer gem** : it has the core functionality that indexing purl public xml into SOLR core. These functionalities are:
 * Reader: two classes to read Purl public xml into PurlxmlModel and to read Mods xml into StanfordMods recrod.
 * Map: it performs basic mapping between the input xml to solr doc hash. It provides basic mapping schema in IndexMapper
 * Write: it writes the solr doc hash into one or more SOLR core.
 
* **base_indexer engine** : it wraps the discovery_indexer functionality with web app sekelton that exposes the functionality with 
 * ItemsController: it exposes a standard APIs interface for all the indexer apps.
 * MainIndexEngine: it is the main library to consume discovery_indexer classes. If you will override/exchanged any of discovery_indexer classes, you will need to inherits your own version of MainIndexEngine
 * Collection: it queries DOR for the collection names, it uses MemoryCache to optimizing the performance. Cache expiring in 1 hr.
 * SolrConfiguration: it reads the SOLR core information as provided by the app and feeds it to the SolrWriter classes. The only implementation now is reading from yaml file.

* **Your App** : it consumes the base_indexer engine and provides the basic configuration. You have the ability to customize any of the functionality provided by discover_indexer or base_indexer engine but you shouldn't override the ItemsController.
