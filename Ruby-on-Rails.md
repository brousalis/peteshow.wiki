#### Helper usage

```ruby
peteshow_include_tag if defined? peteshow_include_tag
```

This will include the JS and CSS needed for Peteshow. You can also give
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