base_indexer engine enables the user to extend/override any of its classes based on the requirement.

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
 * ```get_solr_targets_configs```: returns the solr configuration hash in the format of ```{"target1":{"url"=>"http://localhost/solr/"},"target2":{"url"=>"http://solr-cor.com/solr/"}}```
* The original implementation for these methods calls classes in the [discovery_indexer](https://github.com/sul-dlss/discovery-indexer). 

            def map druid, mods_model, purl_model, collection_names
                  return DiscoveryIndexer::Mapper::IndexerlMapper.new(druid, mods_model, purl_model, collection_name).map 
            end
 * So you can write your logic directly in your overriden methods

            def map druid, mods_model, purl_model, collection_names
              solr_doc = {}
              # I'm mapping, mapping, mapp..
              return solr_doc 
            end

 * or you can extend the classes using [[Extending discovery_indexer classes]]

            def map druid, mods_model, purl_model, collection_names
                  return MyIndexerAPP::SpecializedMapper.new(druid, mods_model, purl_model, collection_name).map 
            end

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
