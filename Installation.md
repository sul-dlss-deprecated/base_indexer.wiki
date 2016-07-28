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

If your Solr index has stored every field, you can also enable in-place editing of solr documents.  This is useful if your Solr document can have fields added by another process, and you want re-indexing of an existing document to retain those additional fields.  For this to work, you will need ALL of your fields to be stored, and then set the "allow_update: true" parameter for the target.  The "allow_update" parameter defaults to false, which results in a complete replacement of any existing Solr document.

    mysolr:
      url: http://solr-cloud/mysolr
    mysolr\:prod:
      url: http://solr-cloud/mysolr
    mysolr\:default:
      url: http://solr-cloud/mysolr
    mysolr:\:updating:
      url: http://solr-cloud/mysolr
      allow_update: true
    mysolr\:slow:
      url: http://solr-cloud/mysolr
      open_timeout: 120
      read_timeout: 120

## Registering the application with StanfordSync
If you need to use the indexer within the StanfordSync environment, the server URI should be registered within discovery-dispatcher app.

## Engine Configuration
In the base_indexer/lib/base_indexer/engine.rb, There are a few configurable parameters:

Memory store cache size is defaulted to 60 MB

     config.cache_store = [:memory_store, { size: 64.megabytes }]

Application version and the Application name 

     config.app_version = '0.0'
     config.app_name = '[You have to override this name in your app]'
