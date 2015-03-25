In some rare cases, you may need to override these classes. However, it is not recommended to change these classes except you know the role of these classes and how it will affect the rest of application

## Extend indexer class
Create a new class that inherits from [BaseIndexer::MainIndexerEngine](https://github.com/sul-dlss/base_indexer_engine/blob/master/lib/base_indexer/main_indexer_engine.rb) and place in the "lib" folder.  Suggested naming convention is "AppIndexerEngine" (e.g. "RevsIndexerEngine").

    class AppIndexerEngine < BaseIndexer::MainIndexerEngine
      # def index(druid, targets) end
      #
      # def delete(druid) end
      #
      # def read_purl(druid) end
      # 
      # def read_mods(druid) end
      #
      # def get_solr_targets_configs() end
    end

* Override the methods that are specific to your indexing needs (probably just the "map" in many cases) to extend/change its functionality.
 * ```
 * ```read_purl```: to read public xml for purl
 * ```read_mods```: to read the mods xml
 * ```get_solr_targets_configs```: returns the solr configuration hash in the format of ```{"target1":{"url"=>"http://localhost/solr/"},"target2":{"url"=>"http://solr-cor.com/solr/"}}```

* Finally, in ```config/initializers/base_indexer.rb``` add the following line to change the ```BaseIndexer.indexer_class``` variable with the full qualified name of your new class.

    ```BaseIndexer.indexer_class = "MyApp::AppIndexerEngine"```
 
## Extend Solr configuration
* Create a new configuration class, e.g., ```MyApp::MySolrConfig``` should extend the [BaseIndexer::SolrConfiguration](https://github.com/sul-dlss/base_indexer_engine/blob/master/lib/base_indexer/solr/solr_configuration.rb) 

        class MySolrConfiguration < BaseIndexer::SolrConfiguration
        
            def read(default_arg=nil)
            end
            
            # @return [Hash] solr configuration in this format
            # @example
            #   {"target1":{"url"=>"http://localhost/solr/"},"target2":{"url"=>"http://solr-cor.com/solr/"}}            
            def get_configuration_hash
            end
        end

* Create base_indexer initializers in config/initializers/base_indexer.rb
* Finally, in ```config/initializers/base_indexer.rb``` add ```BaseIndexer.solr_configuration_class``` variable with the full qualified name of your new class.

    ```BaseIndexer.solr_configuration_class = "MyApp::MySolrConfig"```
