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


### <a name="filter"></a> Ignoring select values 
When filling out forms, 'select' and 'other' are ignored for selectboxes. If you want to add more
to the list, you can do so by:

```javascript
options = {
  filter: ['unemployed', 'value']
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

### <a name="commands"></a><a name="command_events"></a> 

```javascript
options = {
  commands : "<li><a href='#' id='test-command'>Test</a></li>" +
             "<li><a href='#' id='test-command2'>Test2</a></li>",
             
  command_events : function() {

  }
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