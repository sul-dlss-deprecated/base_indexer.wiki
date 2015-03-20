base_indexer_engine is a rails engine responsible for indexing the public accessible digital items at Stanford University Digital Library to its public interface applications such as Searchworks and Revs. 

Installation
Steps to hook the base_indexer engine in your app

Generate new rails app

    rails new my_indexer_app

Edit Gemfile and add the base_indexer gem name 

    gem 'base_indexer'

Run bundle install to download the gem

    bundle install

Mount the engine in your app routes. In config/routes.rb add 

    mount BaseIndexer::Engine, at: '/items'_
