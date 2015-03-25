base_indexer_engine is a rails engine responsible for indexing the public accessible digital items at Stanford University Digital Library to its public interface applications such as Searchworks and Revs. 

![Code Diagram](https://raw.githubusercontent.com/sul-dlss/base_indexer_engine/master/code_diagram.png)

The application will be divided into three parts, discover_indexer gem, base_indexer_engine, and the rails app that will consume both of them.

* **discovery_indexer gem** : it has the core functionality for indexing PURL public XML into a SOLR core. These functionalities are:
 * Reader: two classes to read PURL public XML into PurlxmlModel class and to read MODS XML into StanfordMods class.
 * Map: performs basic mapping between the input XML classes and a Solr doc hash. It provides some SearchWorks-like solr mapping, that you can inherit if it is useful for your core (or override if not).
 * Write: Writes the Solr doc hash into one or more SOLR core.
 
* **base_indexer engine** : it wraps the discovery_indexer functionality with web app skeleton that exposes the functionality with 
 * ItemsController: exposes a standard APIs interface for all the indexer apps.
 * MainIndexEngine: the main library to consume discovery_indexer classes. If you will override/chnage any of discovery_indexer classes, you will need to inherit your own version of MainIndexEngine
 * Collection: it queries DOR for the collection names, using MemoryCache to optimizing the performance (cache expires in 1 hr)
 * SolrConfiguration: reads the Solr core information as provided by the app and feeds it to the SolrWriter classes. The only implementation now is reading from yaml file.

* **Your App** : it consumes the base_indexer engine and provides the basic configuration. You have the ability to customize any of the functionality provided by discover_indexer or base_indexer engine but you shouldn't override the ItemsController.
