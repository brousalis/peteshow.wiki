#### Usage

In order to use the helper, you must first add to your
`config/environments/development|test|staging.rb`:

```ruby
config.peteshow.enabled = true
config.assets.precompile += %w( peteshow.js peteshow.css )
```

Peteshow is disabled by default (just incase...), so you have to
manually enable it using the `config.peteshow.enabled` flag. With Rails
4.1 changes to sprockets, we must also add the files to the asset
pipeline.

Then you can use the helper in your application:

```ruby
peteshow_include_tag if defined? peteshow_include_tag
```

This will include the JS and CSS needed for peteshow. You can also give
it params such as:

```ruby
peteshow_include_tag 'custom' if defined? peteshow_include_tag
```

Where custom is your `peteshow.custom.js` found in
`vendor/assets/javascripts`. Read more about [custom plugins](https://github.com/brousalis/peteshow/wiki/Custom-plugins/)

You can also pass it HTML5 attributes:

```ruby
peteshow_include_tag 'custom', defer: true, async: true if defined? peteshow_include_tag
```