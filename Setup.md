Copy `peteshow.min.js` and `peteshow.css` and add them to your app.

```html
<script src="peteshow.min.js"></script>
<link href="peteshow.css" media="screen" rel="stylesheet" />
```

> **BE CAREFUL:** You don't want to load these files on a
> production environment. If you are using Rails, you can use the
> `peteshow` gem to help. [Read more](https://github.com/brousalis/peteshow/wiki/Ruby-on-Rails) about the gem.

### Ruby on Rails

#### Installation

Add to your `Gemfile`:

```ruby
gem 'peteshow'
```

If you do not want the gem to load in production:

```ruby
group :development, :test, :staging do
  gem 'peteshow'
end
```

You can then utilize the `peteshow_include_tag` helper and
`config.peteshow.enabled` flag. [Read more](https://github.com/brousalis/peteshow/wiki/Ruby-on-Rails) about how they work.

#### Initializing

To use the helper, you must add to your `config/environments/development|test|staging.rb`

```ruby
config.peteshow.enabled = true
config.assets.precompile += %w( peteshow.min.js peteshow.css )
```

If you have a [custom plugin](https://github.com/brousalis/peteshow/wiki/Custom-plugins) in `vendor/assets/javascripts/peteshow.custom.js` change the line above to:

```ruby
config.assets.precompile += %w( peteshow.min.js peteshow.custom.js peteshow.css )
```
>Peteshow is disabled by default (just incase...), so you have to manually enable it using the `config.peteshow.enabled` flag. With Rails 4.1 changes to sprockets, we must also add the files to the asset pipeline.

You can also make an initializer, `config/initializers/peteshow.rb`:

```ruby
Peteshow.configure do |config|
  config.enabled = true
end
```

Just remember to make sure its disabled in your production environment config.