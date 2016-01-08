Autotune has a list of supported of themes in the config. 

By default, it supports a `:generic` theme. To add your own theme, add it to the [list](https://github.com/voxmedia/autotune/blob/master/rails_template.rb#L71-L76) under `config\initializers\autotune.rb`.

Example:
```rb
conf.themes = {
  # :theme_name  => 'Nice display name',
    :generic     => 'Generic',
    :mynewsorg   => 'My news organization'
  }
```

Once the theme is added to the config, users can be authorized to use the theme. See instructions [here](https://github.com/voxmedia/autotune/wiki/Authentication#adding-authorization).
