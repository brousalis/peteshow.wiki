Create a file named `peteshow.*.js`, such as `peteshow.custom.js` and include it after the main Peteshow library.

> **NOTE:** If you are using Rails, create the file in your `vendor/assets/javascripts` folder. This avoids issues with the asset pipeline. 
> You can also put `//= stub 'peteshow.min.js'` if you see Peteshow is being included.

#### Basic plugin

```javascript
var options = {
}

$(function() {
  Peteshow.init(options)
})
```

#### Options options
The following options exist and can be overridden: 
<table>
  <tr>
    <th>Name</th><th>Default</th><th>Description</th>
  </tr>
  <tr>
    <td>emailPrefix</td><td>test-</td><td>Prefix for your generated email addresses. Random numbers are added to the end</td>
  </tr>
  <tr>
    <td>emailDomain</td><td>enova.com</td><td>The domain for your generated email addresses</td>
  </tr>
  <tr>
    <td>form</td><td>.registration,<br> .login, <br> .simple_form,</td><td>The ID or class of the form/forms you want to be filled out with Peteshow</td>
  </tr>
  <tr>
    <td>blur</td><td>false</td><td>Triggers the .blur() event after filling out an input.</td>
  </tr>
</table>

To override them, add them to the options hash of your plugin:

```javascript 
options = {
  emailDomain : 'cashnetusa.com',
  emailPrefix : 'customer-',
  form        : '#login, .new_customer, .test_form'
}
```

[Read more](https://github.com/brousalis/peteshow/wiki/Custom-plugins/) about how to customize the functionality of Peteshow using the options hash.