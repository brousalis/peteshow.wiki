# Peteshow

Peteshow is a javascript plugin for filling out forms with fake data for testing purposes. You can configure the functionality by creating a custom plugin.

## Setup

Copy `peteshow.min.js` and `peteshow.css` and add them to your app.

**BE CAREFUL:** You don't want to load these files on a
production environment. If you are using Rails, you can use the
`peteshow` gem to help.

The Peteshow menu will appear on the upper-left of the browser page. You can also hit the '`' key to toggle the Peteshow menu.

![Imgur](http://i.imgur.com/E4OLrIx.png)

![Imgur](http://i.imgur.com/G95rfW9.png)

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
`config.peteshow.enabled` flag. Read below to see how those work.

#### Usage

1. Add to your `config/environments/development|test|staging.rb`:
```ruby
  config.peteshow.enabled = true
  config.assets.precompile += %w( peteshow.js peteshow.css )

2. Add the helper in your view (<head> tag)
```ruby
peteshow_include_tag if defined? peteshow_include_tag
```

```ruby
peteshow_include_tag 'custom' if defined? peteshow_include_tag
peteshow_include_tag 'custom', defer: true, async: true if defined? peteshow_include_tag
```

Where custom is your `peteshow.custom.js` found in
`vendor/assets/javascripts`. You can read more about custom plugins
below.

## Customization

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

### Features
<table>
  <tr>
    <th>Name</th><th>Description</th>
  </tr>
  <tr>
    <td><a href="#rules">rules</a></td><td>The pairing of input to value you want to be executed when filling out forms. These ignore hidden inputs</td>
  </tr>
  <tr>
    <td><a href="#special_rules">special_rules</a></td><td>Called after the rules and can include custom javascript</td>
  </tr>
  <tr>
    <td><a href="#ignore">ignore</a></td><td>An array of input IDs you wish to have fill out forms ignore</td>
  </tr>
  <tr>
    <td><a href="#force">force</a></td><td>Similar to rules, but can be used for hidden inputs</td>
  </tr>
  <tr>
    <td><a href="#reuse">reuse</a></td><td>Define input selectors to be saved and reused on certain URLs</td>
  </tr>
  <tr>
    <td><a href="#commands">commands</a></td><td>Used to add additional menu items</td>
  </tr>
  <tr>
    <td><a href="#command_events">command_events</a></td><td>Used to add control additional menu items added with `commands`</td>
  </tr>
  <tr>
    <td><a href="#events">events</a></td><td>Used in the off chance you need to add extra javascript on Peteshow's init</td>
  </tr>
</table>


### <a name="rules"></a> Adding new rules to fill out forms
To add or override support for specific inputs, you add a rules hash to the options. Remember, by default this ignores hidden inputs. Use force to fill out hidden inputs.

```javascript
ssn = function() {
  var x = Peteshow.random_number(9)();
  return function() {
    return x.substr(0, 3) + '01' + x.substr(5)
  }
},
options = {
  rules : {
    'input[class=selector]' : 'value',
    'input[name*=ssn]'      : ssn(),
    'input[name^=selector]' : Faker.Name.firstName(),
    '#name_of_input'        : Peteshow.random_number(5), // length
    '#name_of_input'        : Peteshow.random_number(6, '0123'), // length, prefix
    '#name_of_input'        : Peteshow.random_letters(5), // length
    '#name_of_input'        : Peteshow.random_chars(5, 'asdf'), // length, chars
    '#name_of_input'        : Peteshow.random_email(),
    '#name_of_input'        : Peteshow.random_date(),
  }
}
```

As you can see, the value can either be a function or string, and you also have access to the [Faker.js](https://github.com/Marak/Faker.js/) library that is included in the peteshow core, as well as several helpers.

Another thing to notice is when we use a custom function, it is wise to wrap the return in a lambda (return function() { }), so that it uses a randomly generated value every time you 'Fill Out Forms'

### <a name="special_rules"></a> Special rules

You can add special rules which may not fit the convention above, but will also be called when filling out forms. You can put any javascript in here.

```javascript
options = {
  special_rules : function() {
    if ($('.extra_div').length) {
      $('input[name*=first_name]').val($('input[name*=last_name]').val())
    }
  }
}
```

### <a name="ignore"></a> Ignoring fields
If you want to have Peteshow ignore a specific field, add the following to your plugin:

```javascript
options = {
  ignore : [
    'registration_company_name'
  ]
}
```

Notice it is an array of strings, where the string is the _ID_ of your element. 


### <a name="filter_select"></a> Ignoring select values 
When filling out forms, 'select' and 'other' are ignored for selectboxes. If you want to add more
to the list, you can do so by:

```javascript
options = {
  filter_select : ['unemployed', 'value']
}
```

### <a name="reuse"></a> Reuse values on additional pages
For situations where you need to reuse a value you have randomly generated, like signing the contract, you can use the reuse option:

```javascript
options = {
  reuse : {
    'input[name*=first_name]' : 'contract',
    'input[name*=last_name]'  : 'contract',
    'input[name*=birth]'      : 'contract'
  }
}
```

### <a name="commands"></a><a name="command_events"></a> Adding additional menu options
To add new menu options to your plugin, add the following to your options hash:

```javascript
options = {
  commands : "<li><a href='#' id='test-command'>Test</a></li>" +
             "<li><a href='#' id='test-command2'>Test2</a></li>",
             
  command_events : function() {
    $('#test-command').on('click', function(){ 
      alert(1) 
    })
  }
}
```

### <a name="events"></a> Adding init events
In the off chance you need to perform some additional javascript on init, add it to the events hash:

```javascript
options = {
  events : function() {
    console.log('loaded');
  }
}
```

## Change Log

##### July 3, 2014 [v0.1.0](https://github.com/brousalis/peteshow/tree/v0.1.0)
+ First alpha release