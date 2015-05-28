Autotune is a [Rails engine](http://guides.rubyonrails.org/engines.html#what-are-engines-questionmark) that you can use in your own app.

You'll need to setup a new Rails app to start. First make sure you have redis, sqlite, some sort
of ruby, and rails.

```sh
gem install rails
```

Then create a new rails app:

```sh
rails new autotune_app -m https://raw.githubusercontent.com/voxmedia/autotune/master/rails_template.rb
```
Now your autotune rails project is ready to go. 

To start the server, run the following
```sh
cd autotune_app
bundle exec foreman start
```