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

### Features
<table>
  <tr>
    <th>Name</th><th>Description</th>
  </tr>
  <tr>
    <td><a href="#rules">rules</a></td><td>The pairing of input to value you want to be executed when filling out forms. These ignore hidden inputs</td>
  </tr>
  <tr>
    <td><a href="#special">special</a></td><td>Called after the rules and can include custom javascript</td>
  </tr>
  <tr>
    <td><a href="#ignore">ignore</a></td><td>An array of input IDs you wish to have fill out forms ignore</td>
  </tr>
  <tr>
    <td><a href="#force">force</a></td><td>Similar to rules, but can be used for hidden inputs</td>
  </tr>
  <tr>
    <td><a href="#filter">filter</a></td><td>Filters out options fromselect boxes</td>
  </tr>
  <tr>
    <td><a href="#reuse">reuse</a></td><td>Define input selectors to be saved and reused on certain URLs</td>
  </tr>
  <tr>
    <td><a href="#commands">commands</a></td><td>Used to add additional menu items</td>
  </tr>
  <tr>
    <td><a href="#events">events</a></td><td>Used in the off chance you need to add extra javascript on Peteshow's init</td>
  </tr>
</table>


### <a name="rules"></a> Adding new rules to fill out forms
To add or override support for specific inputs, you add a rules hash to the options. 

> By default this **ignores** hidden inputs. Use [force](https://github.com/brousalis/peteshow/wiki/Customization/#force) to fill out hidden inputs.

```javascript
function ssn() {
  var x = Peteshow.randomNumber(9)(); // because its a lambda
  return function() {
    return x.substr(0, 3) + '01' + x.substr(5)
  }
}

var options = {
  rules : {
    'input[class=selector]' : 'value',
    'input[name*=ssn]'      : ssn(),
    'input[name^=selector]' : Faker.Name.firstName(),
    '#name_of_input'        : Peteshow.randomNumber(5), // length
    '#name_of_input'        : Peteshow.randomNumber(6, '0123'), // length, prefix
    '#name_of_input'        : Peteshow.randomLetters(5), // length
    '#name_of_input'        : Peteshow.randomChars(5, 'asdf'), // length, chars
    '#name_of_input'        : Peteshow.randomEmail(),
    '#name_of_input'        : Peteshow.randomDate()
  }
}
```

As you can see, the value can either be a function or string, and you also have access to the [Faker.js](https://github.com/Marak/Faker.js/) library that is included in the Peteshow core, as well as several helpers.

>  Another thing to notice is when we use a custom function, it is wise to wrap the > return in a lambda (return function() { }), so that it uses a randomly generated 
> value every time you 'Fill Out Forms'

### <a name="special"></a> Special rules

You can add special rules which may not fit the convention above, but will also be called when filling out forms. You can put any javascript in here.

```javascript
options = {
  special: function() {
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


### <a name="force"></a> Force values of certain inputs
For situations where you need to reuse a value you have randomly generated, like signing the contract, you can use the reuse option:

```javascript
options = {
  force : {
    'input[type=hidden]' : 'asdf'
  }
}
```

### <a name="filter"></a> Ignoring select values 
When filling out forms, 'select' and 'other' are ignored for selectboxes. If you want to add more
to the list, you can do so by:

```javascript
options = {
  filter: ['unemployed', 'value']
}
```

### <a name="events"></a> Adding init events

In the off chance you need to perform some additional javascript on init, add it to the events hash.

To bind events to the commands you add in the `commands` option, add them here.

```javascript
options = {
  events : function() {
    console.log('loaded');

    $('#test-command').on('click', function(){ 
      alert(1) 
    })
  }
}
```