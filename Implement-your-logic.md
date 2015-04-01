base_indexer_engine comes with a built in PURL reader, XML->Solr mapper, Solr writer, and general indexer classes. As these classes (especially the mapper) may not fit with differing indexing application needs, you have the ability to override these classes and implement your own code. In this page, we will describe the common case to override the mapper class.

# Extend Mapper

* Inherits from GeneralMapper: The GeneralMapper class provides a basic mapping schema for the Solr doc, based on SearchWorks requirements. You have to inherit your new mapper class from GeneralMapper. The new class should be located in the "lib" directory of your Rails application.

 * If your schema is similar to SearchWorks schema, you can decorate the hash output of the convert_to_solr_doc method to further add/remove fields as necessary. You can have a look at the fields and helper methods supported by this class from [here](https://github.com/sul-dlss/discovery-indexer/blob/master/lib/mapper/general_mapper.rb).

          class MyMapper < GeneralMapper
            def initialize(druid, modsxml, purlxml, collection_names={})
              super druid, modsxml, purlxml, collection_names
            end  
            
            # You have access to these instance variables:
            # @druid = object pid (no "druid:" prefix)
            # @modsxml == Stanford::Mods::Record class object (@modsxml.mods_ng_xml == Nokogiri document (for custom parsing)
            # @purlxml == DiscoveryIndexer::InputXml::PurlxmlModel class object (@purlxml.public_xml == Nokogiri document (for custom parsing)
            # @collection_names == hash of collections the @druid belongs to (key = collection druid, value = collection name)                 
            def convert_to_solr_doc()
    	      solr_doc = super
   	      # add remove from solr_doc hash as needed for your app
    	      return new_solr_doc
            end
          end

 * To see the available parsed values on the @purlxml object, look at https://github.com/sul-dlss/discovery-indexer/blob/master/lib/reader/purlxml_model.rb .  Documentation: http://www.rubydoc.info/gems/discovery-indexer
 * To see the available methods on the @modsxml object, look at the StanfordMods documentation: http://www.rubydoc.info/github/sul-dlss/stanford-mods/Stanford
 * You can also parse the full public XML and/or the MODs as needed via the Nokogiri documents provided.
 * If your Solr schema is completely different from the general schema provided by GeneralMapper class, you can override the method completely. You still have an access to the rest of helpers methods if you want to use them in your implementation.

          class MyMapper < GeneralMapper
            def initialize(druid, modsxml, purlxml, collection_names={}) # you are provided with mods and purl xml
              super druid, modsxml, purlxml, collection_names
            end  
            
            # See the example above for the instance variables you have access to                       
            def convert_to_solr_doc()
              solr_doc={}
	          ...   # you generate a full solr doc hash
              return solr_doc hash
            end
          end

* In ```config/initializers/base_indexer.rb``` add ```BaseIndexer.mapper_class_name``` variable with the fully qualified name of your new class. You may need to create the "base_indexer.rb" file if it does not exist.  e.g.

    ```BaseIndexer.mapper_class_name = "MyMapper"```
	