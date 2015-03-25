## Extend Mapper
The GeneralMapper interface and its implementation, IndexMapper, map the input XML (public purl and MODs) to a Solr doc hash. There are two methods to build a specialized indexer for a specific Solr index (such as Searchworks or Revs):

### Inherits from IndexMapper
IndexMapper class provides a basic mapping schema for the solr doc, it is designed based on Searchworks requirements. You can inherit from IndexMapper if your schema is similar to searchworks schema.  In this case, you will have a solr_doc hash starting point with common solr fields, then you can decorate the hash to further add/remove fields as necessary.

    class SpecializedMapper < IndexMapper
      def initialize(druid, modsxml, purlxml, collection_names={})
        super druid, modsxml, purlxml, collection_names
      end  
      
      def map()
	  	solr_doc = super.map()
		# add remove from solr_doc hash as needed for your app
		return new_solr_doc
      end
    end

### Inherit from GeneralMapper
If your solr schema is completely different from the general schema provided by IndexMapper class, you can inherit your class directly from the GeneralMapper interface.

    class SpecializedMapper < GeneralMapper
      def initialize(druid, modsxml, purlxml, collection_names={}) # you are provided with mods and purl xml
        super druid, modsxml, purlxml, collection_names
      end  
      
      def map()
        solr_doc={}
	    ...   # you generate a full solr doc hash
        return solr_doc hash
      end
    end
	
#