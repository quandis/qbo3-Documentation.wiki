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

## jQuery

Configuring `CORS` requires custom headers for each call, and results in a great deal of code duplication. This can be avoided by building a custom wrapper for the jQuery `ajax()` function. Here we declare a function called `qbo()` which holds our `CORS` headers:

```
function qbo(url, success, data) {
    $.ajax({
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

The headers above are required for each `CORS` request made to QBO, and so we isolate them in order that any future changes can be made in one place.

We also pass in a `success()` function, as different calls to the QBO REST API will need to perform different actions on success.

This function will be used in each of the examples below.

### Logging In

Given our HTTP Request module defined above, we can define a simple function for logging in:

```
function login(){
    var url = "http://demo.quandis.net/Security/Person.ashx/Select?ID=1&Output=Json";
    var success = function (json) {
        console.log(json);
        $('#testing').text("Login Status: true");
    };
    qbo(url, success, null);
}
```

### Editing and Saving a Form

Form data can be retrieved with the following function. We need to pass three parameters to our qbo Http Request function:

* url: our base URL for the request
* data: our parameters for the method called in the URL
* success: our custom success method for this function

```
function retrieveForm() {
    var url = "http://demo.quandis.net/Decision/ImportForm.ashx/Select?Output=Json";
    var data = {ImportFormID: 41};
    var success = function (json) {
        formData = transformResponse(json);
        populateForm(formData);
    };
    qbo(url, success, data);
}
```

Form data can be saved with a similar function.

```
function saveForm() {
    var data = getFormData(formData);
    var url = "http://demo.quandis.net/Decision/ImportForm.ashx/Save?Output=Json";
    var success = function (json) {
        formData = transformResponse(json);
        populateForm(formData);
    };
    qbo(url, success, data);
}
```

In both of the methods above, there are some helper functions being used. `populateForm()` is a placeholder for the purposes of this demo. It simply places values retrieved from QBO into form fields:

```
function populateForm(data) {
    $('#form').html(JSON.stringify(data, undefined, 2));
    $('#field').val(data.Available);
    $('#testCheck').attr('checked', data.TestCheck);
    $('#testDate').val(data.TestDate);
}
```

`getFormData()` is also a placeholder for the purposes of this demo. It simply pulls the values from form fields.

```
function getFormData(data) {
    data.Available = $('#field').val();
    data.TestCheck = $('#testCheck').prop('checked');
    return data;
}
```

`transformResponse()` is a helper method that normalizes the JSON data received from QBO, so that all data can be used easily. QBO JSON responses include a `XmlData.ImportFormXml` array. `transformResponse()` moves items in `XmlData.ImportFormXml` to the root of the JSON object `transformResponse()` also performs some type conversion, converting String of value `true` and `false` to Boolean values

```
function transformResponse(data) {
    $.each(data.XmlData.ImportFormXml, function (index, value) {
        if (value === "true") {
            value = true
        };
        if (value === "false") {
            value = false
        };
        data[index] = value;
        console.log(value);
    });
    delete data.XmlData;
    return data;
}
```

## BackboneJS

### Configuring CORS Headers

```
qbo.fetch = function(){
  $.ajax({
        type: 'POST',
        url: qbo.url,
        crossDomain: false,
        username: "ChangeToYourEmail@company.com",
        password: "ChangeToYourPassword",
        headers: {
            'qboAutomation': true
        },
        xhrFields: {
            withCredentials: true
        }
    }).success(qbo.success);
};
```

### Logging In

```
var QBO = Backbone.Model.extend({});
var qbo = new QBO();
qbo.url = "http://demo.quandis.net/Security/Person.ashx/Select?ID=1&Output=Json";

qbo.success = function(json){
  qbo.set({data: json});
  qboView.render();
};

qbo.fetch = function(){
  $.ajax({
        type: 'POST',
        url: qbo.url,
        crossDomain: false,
        username: "ChangeToYourEmail@company.com",
        password: "ChangeToYourPassword",
        headers: {
            'qboAutomation': true
        },
        xhrFields: {
            withCredentials: true
        }
    }).success(qbo.success);
};

qbo.fetch();

var QBOView = Backbone.View.extend({
  render: function(){
    var data = JSON.stringify(this.model.get('data'), undefined, 2);
    var html = '<div>' + data + '</div>';
    $('#test').html(html);
  }
});
var qboView = new QBOView({model: qbo});
```

