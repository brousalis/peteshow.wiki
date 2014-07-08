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