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

### Overriding options
The following options exist and can be overridden: 
<table>
  <tr>
    <th>Name</th><th>Default</th><th>Description</th>
  </tr>
  <tr>
    <td>email_prefix</td><td>test-</td><td>Prefix for your generated email addresses. Random numbers are added to the end</td>
  </tr>
  <tr>
    <td>email_domain</td><td>enova.com</td><td>The domain for your generated email addresses</td>
  </tr>
  <tr>
    <td>menu_toggle_key</td><td>192 (~)</td><td>The key code used to toggle the Peteshow menu</td>
  </tr>
  <tr>
    <td>full_toggle_key</td><td>80 (P)</td><td>The key code used to completely hide / show Peteshow</td>
  </tr>
  <tr>
    <td>form</td><td>.registration,<br> .login, <br> .simple_form,</td><td>The ID or class of the form/forms you want to be filled out with Peteshow</td>
  </td>
</table>

To override them, add them to the options hash of your plugin:

```javascript 
options = {
  email_domain : 'cashnetusa.com',
  email_prefix : 'customer-',
  menu_toggle_key   : '192', // not recommended
  full_toggle_key   : '80', // not recommended
  form         : '#login, .new_customer, .test_form'
}
```