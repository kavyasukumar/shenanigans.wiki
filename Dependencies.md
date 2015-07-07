Autotune is an opensource tool and in turn relies on a number of opensource tools and technology. 

Listed below are some of the libraries used.

> The list is provided for the purpose of aiding in setting up your environment and debugging. It is not a complete list of dependencies.

#### [Alpaca Forms](http://alpacajs.org/)
Autotune uses Alpaca to generate forms from blueprint configs.

#### [Backbone.js](http://backbonejs.org/)
Backbone is the javascript MVC framework used in Autotune UI

#### [Bootstrap](http://getbootstrap.com/)
Framework for UI

#### [Bundler](http://bundler.io/)
Gem management

#### [MySql](https://www.mysql.com/)
Database to store project and blueprint metadata

#### [npm](https://www.npmjs.com/)
Package management

#### [PhantomJS](http://phantomjs.org/)
PhantomJS is used for capturing project screenshots

#### [Redis](http://redis.io/)
Redis is used by Resque to schedule async jobs. It is also used for pub/sub to provide real-time status update via server-sent events.

#### [Resque](https://github.com/resque/resque)
Resque is used for managing background jobs for cloning, syncing and building projects and blueprints.

#### [Ruby on Rails](http://rubyonrails.org/)
Autotune is built as a Rails engine

#### [Unicorn](https://rubygems.org/gems/unicorn/versions/4.9.0)
Default HTTP server

***
In addition to the ones listed above, Autotune uses numerous gems. See [Gemfile](https://github.com/voxmedia/autotune/blob/master/Gemfile.lock) for a complete list.
