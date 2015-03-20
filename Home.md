base_indexer_engine is a rails engine responsible for indexing the public accessible digital items at Stanford University Digital Library to its public interface applications such as Searchworks and Revs. 

# Installation
Steps to hook the base_indexer engine in your app

Generate new rails app

    rails new my_indexer_app

Edit Gemfile and add the base_indexer gem name 

    gem 'base_indexer'

Run bundle install to download the gem

    bundle install

Mount the engine in your app routes. In config/routes.rb add 

    mount BaseIndexer::Engine, at: '/items'

# Basic configuration
## Configuration variables
You need to override two values in your configuration, it should be added to the config/environments/[your_environment].rb

    Rails.application.configure do
       config.solr_config_file_path = "#{config.root}/config/solr.yml"
    end
    DiscoveryIndexer::PURL_DEFAULT='http://purl.stanford.edu/'

## Solr Configuration
It's a yaml file that lists the connection urls for the different targets. The target name should be identical to the value in the release tag for the automatic indexing or the target params for the on-demand request. You should write the full qualified name, if you have multiple names for the same connection, it should be repeated, e.g., mysolr, mysolr:defaul, or mysolr:prod.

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
