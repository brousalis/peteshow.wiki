You can add additional functionality as needed to Peteshow. Create your plugin named `peteshow.custom.js` in either assets or vendor, then do:

```erb
<%= peteshow_include_tag 'custom' if defined? peteshow_include_tag %>
```

*NOTE:* If you are using `//= require_tree .` in your assets manifest file (application.js), you HAVE to add `//= stub peteshow.GB`


### Basic plugin

```javascript
options = {
}

$(function() {
  Peteshow.init(options)
})
```
