base_indexer_engine is a rails engine responsible for indexing the public accessible digital items at Stanford University Digital Library to its public interface applications such as Searchworks and Revs. 

# Installation
Steps to hook the base_indexer engine in your app

Generate new rails app.  Suggested naming convention is "appname-indexer-service", e.g. "revs-indexer-service" or "sw-indexer-service"

    rails new my_indexer_app

Edit Gemfile and add the base_indexer gem name 

    gem 'base_indexer'

Run bundle install to download the gem

    bundle install

Mount the engine in your app routes. In config/routes.rb add 

    mount BaseIndexer::Engine, at: '/items'

# Basic configuration
## Configuration variables
You need to override two values in your configuration, it should be added to the ```config/environments/[your_environment].rb```  If these values are the same for all Rails environments, you can put this in ```config/application.rb```

    Rails.application.configure do

       .......

       config.solr_config_file_path = "#{config.root}/config/solr.yml"
       config.autoload_paths += %W(#{config.root}/lib)  # this will autoload any files in your lib directory
      
       ........

    end
    DiscoveryIndexer::PURL_DEFAULT='http://purl.stanford.edu/'

## Solr Configuration
It's a yaml file that lists the connection urls for the different targets. The target name should be identical to the value in the release tag for the automatic indexing or the target params for the on-demand request. You should write the full qualified name, if you have multiple names for the same connection, it should be repeated, e.g., mysolr, mysolr:defaul, or mysolr:prod.  In the example below "mysolr" is the name of the release tag, e.g. "revs", "sw".

    mysolr:
      url: http://solr-cloud/mysolr
    mysolr\:prod:
      url: http://solr-cloud/mysolr
    mysolr\:default:
      url: http://solr-cloud/mysolr
    mysolr\:slow:
      url: http://solr-cloud/mysolr
      open_timeout: 120
      read_timeout: 120

# Advanced configuration
base_indexer engine enables the user to extend/override any of its classes based on the requirement. 
## Extend Solr configuration
* Create a new configuration class, e.g., ```MyApp::MySolrConfig``` should extend the [BaseIndexer::SolrConfiguration].(https://github.com/sul-dlss/base_indexer_engine/blob/master/lib/base_indexer/solr/solr_configuration.rb) 
* Create base_indexer initializers in config/initializers/base_indexer.rb
* Add the following line to change the ```BaseIndexer.solr_configuration_class``` variable with the full qualified name of your new class.

    ```BaseIndexer.solr_configuration_class = "MyApp::MySolrConfig"```


## Extend indexer class
Create a new class that inherits from [BaseIndexer::MainIndexerEngine](https://github.com/sul-dlss/base_indexer_engine/blob/master/lib/base_indexer/main_indexer_engine.rb) and place in the "lib" folder.  Suggested naming convention is "AppIndexerEngine" (e.g. "RevsIndexerEngine").

    class AppIndexerEngine < BaseIndexer::MainIndexerEngine
      # def read_purl(druid) end
      # 
      # def read_mods(druid) end
      #
      # def map(druid, mods_model, purl_model, collection_names)
      #     # your custom code here
      #  NOTES: 
      #   mods_model == Stanford::Mods::Record class object, methods: http://www.rubydoc.info/github/sul-dlss/stanford-mods
      #   mods.mods_ng_xml == Nokogiri document (for custom parsing)
      #   purl_model == DiscoveryIndexer::InputXml::PurlxmlModel class object, methods: http://www.rubydoc.info/gems/discovery-indexer/0.2.1/DiscoveryIndexer/InputXml/PurlxmlModel
      #   purl_model.public_xml == Nokogiri document (for custom parsing)
      # end
      #
      # def write(druid, solr_doc, targets, solr_targets_configs) end
      # def get_solr_targets_configs() end
    end

* Override the methods that are specific to your indexing needs (probably just the "map" in many cases) to extend/change its functionality.
 * ```read_purl```: to read public xml for purl
 * ```read_mods```: to read the mods xml
 * ```map```: to map the xml items to solr_doc hash
 * ```write```: to write the solr_doc hash into the targets solr cores
 * ```get_solr_targets_configs```: returns the solr configuration hash in the format of {"target1":{"url"=>"http://localhost/solr/"},"target2":{"url"=>"http://solr-cor.com/solr/"}}
* These methods use classes in the discovery_indexer [gem](https://rubygems.org/gems/discovery-indexer) [code](https://github.com/sul-dlss/discovery-indexer). To override any of these classes, please refer to its documentation.
* Add the following line to change the ```BaseIndexer.indexer_class``` variable with the full qualified name of your new class.

    ```BaseIndexer.indexer_class = "MyApp::AppIndexerEngine"```