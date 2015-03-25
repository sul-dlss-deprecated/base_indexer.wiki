base_indexer_engine comes with built in reader, mapper, writer, indexer classes. As long as these classes may not fit with all the indexing applications, you have the ability to override these classes and implement your own code. In this page, we will describe the common case to override the mapper class.

# Extend Mapper

* Inherits from GeneralMapper: The GeneralMapper class provides a basic mapping schema for the solr doc, it is designed based on Searchworks requirements. You have to inherit your new mapper class from GeneralMapper. The new class should be located in lib directory in your application.

 * If your schema is similar to searchworks schema, you can decorate the hash output of map method to further add/remove fields as necessary. You can have a look to what are the fields and helper methods supported by this class from [here](https://github.com/sul-dlss/discovery-indexer/blob/master/lib/mapper/general_mapper.rb).

          class MyMapper < GeneralMapper
            def initialize(druid, modsxml, purlxml, collection_names={})
              super druid, modsxml, purlxml, collection_names
            end  
            
            # You have access to these global variables @druid, @modsxml, @purlxml, @collection_names                 
            def map()
    	      solr_doc = super.map()
   	      # add remove from solr_doc hash as needed for your app
    	      return new_solr_doc
            end
          end

 * If your solr schema is completely different from the general schema provided by GeneralMapper class, you can override the method completely. You still have an access to the rest of helpers methods if you want to use them in your implementation.

          class MyMapper < GeneralMapper
            def initialize(druid, modsxml, purlxml, collection_names={}) # you are provided with mods and purl xml
              super druid, modsxml, purlxml, collection_names
            end  
            
            # You have access to these global variables @druid, @modsxml, @purlxml, @collection_names                           
            def map()
              solr_doc={}
	          ...   # you generate a full solr doc hash
              return solr_doc hash
            end
          end

* In ```config/initializers/base_indexer.rb``` add ```BaseIndexer.mapper_class_name``` variable with the full qualified name of your new class.

    ```BaseIndexer.mapper_class_name = "MyMapper"```
	