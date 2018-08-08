QBO APIs can be called from other UI frameworks to enable customers to create custom user interfaces.

## AngularJS

Configuring CORS requires custom HTTP headers for each call, and results in a great deal of code duplication.
This can be avoided by registering a QBO Service with our [Angular](http://blog.pluralsight.com/angularjs-step-by-step-services) module.

Here we declare an Angular module called `quandisDemo`, and register an Angular service called QBO:

```
angular.module('quandisDemo').factory('qbo', function ($http) {
    return {
        request: function (url, params, success) {
            $http({
                method: 'POST',
                url: url,
                params: params,
                crossDomain: false,
                headers: {
                    'qboAutomation': true
                },
                withCredentials: true,
                responseType: 'json'
            }).success(success);
        }
    };
});
```

The headers above are required for each `CORS` request made to QBO, and so we isolate them in order that any future changes can be made in one place.

We also pass in a success() method, as each controller that call this `CORS` request factory will have specific needs in a success function.

This module will be used in each of the examples below.

### Logging In

Given our CORS request factory above, logging in is fairly simple:

```
angular.module('quandisDemo').controller('LoginController', function (qbo) {
    var login = this;
    login.url = "http://demo.quandis.net/Security/Person.ashx/Select?ID=1&Output=Json";
 
    login.success = function (data) {
        console.log('You have logged in.');
    };
    qbo.request(login.url, login.params, login.success);
});
```

This login module will prompt a user for a login, and pass the url, username, password, and success function to the `CORS` request factory.

Each of the examples below will also use this module. 

### Creating and Editing a Form 
    
#### Date fields

QBO delivers dates in UTC format, which Angular does not natively display in a Date field. The following filter can be applied to UTC dates in order that the Angular `DatePicker` will load dates correctly:

```
angular.module('quandisDemo').filter('myDate', function($filter){
    return function(input){
        var _date = $filter('date')(new Date(input), 'yyyy-MM-dd');
        return _date;
    };
});
```

When JSON is received as the result of an HTTP request, dates can be filtered in the following manner:

```
task.formData.TestDate = $filter('myDate')(task.formData.TestDate);
```

The date can then be displayed in a input field:

```
<div>Date:
    <input type="date" ng-model="task.formData.TestDate"/>
</div>
```

When we save an updated form, Date field values should be parsed as such:

```
task.formData.TestDate = new Date(task.formData.TestDate).toISOString();
```

## EmberJS

### Centralize configuring CORS headers:

```
function qbo(url, success, data) {
    return $.ajax({
        type: 'POST',
        dataType: 'json',
        url: url,
        data: data,
        crossDomain: false,
        username: "ChangeToYourEmail@company.com",
        password: "ChangeToYourPassword",
        headers: {
            'qboAutomation': true
        },
        xhrFields: {
            withCredentials: true
        }
    }).success(success);
}
```

### Logging In

```
function login() {
    var result = null;
    var url = "http://demo.quandis.net/Security/Person.ashx/Select?ID=1&Output=Json";
    var success = function (json) {
        console.log(json);
        return json;
    };
    return qbo(url, success, null);
}
```

```
App.IndexRoute = Ember.Route.extend({
  model: function() {
    return login();
  }
});
```

```
<body>
  <script type="text/x-handlebars">
    <h2>Welcome to Ember.js</h2>
    {{outlet}}
  </script>

  <script type="text/x-handlebars" data-template-name="index">
    <ul>
    <li>
     First Name: {{model.FirstName}}
     </li>
     <li>
     Last Name: {{model.LastName}}
     </li>
     <li>
     Email: {{model.Person}}
     </li>
    </ul>
  </script>
</body>
```

### Performing a Matrix Lookup

```
App.Router.map(function() {
  this.route('matrix');
});
```

```
App.MatrixRoute = Ember.Route.extend({
  model: function(){
    return matrixLookup();
  }
});
```

```
function matrixLookup() {
    var url = "http://demo.quandis.net/Application/Matrix.ashx/Lookup?Output=Json";
    var data = {
        Client: "Acme Tools",
        MatrixID: 7,
        Measure: "Amount"
    };
    var success = function(json){
        console.log(json);
        return json;
    };
    return qbo(url, success, data);
}
```

```
<body>
  <script type="text/x-handlebars">
    <h2>Welcome to Ember.js</h2>
    {{outlet}}
  </script>
  <script type="text/x-handlebars" data-template-name="index">
    <ul>
     {{model.Person}}
    </ul>
    {{#link-to 'matrix' tagName='button'}}
      Get Matrix
    {{/link-to}}
  </script>
  <script type="text/x-handlebars" data-template-name="matrix">
  Test Matrix:
  {{model}}
  </script>
</body>
```
