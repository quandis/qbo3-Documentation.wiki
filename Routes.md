QBO supports a full REST API using custom routes. By default, QBO core method signatures are mapped to concrete classes via web handlers that implement an abstract `HttpAsyncHandler`, which implements Microsoft's native `HttpTaskAsyncHandler`. For example, Message functionality is invoked with the following relative URLs:

```
POST /Message/Message.ashx/Save?Subject=My First Message
GET /Message/Message.ashx/Summary?ID=1
POST /Message/Message.ashx/Send?To=someone@acme.com&Subject=Hello World
POST /Message/Message.ashx/Delete?ID=1
```

Custom routes can be used to support a standard RESTful API, like this:

```
PUT /messages?Subject=My First Message
GET /messages/1
POST /messages/Send?To=someone@acme.com&Subject=Hello World
DELETE /messages/1
```

## Standard Routes

Below are the standard routes that are part of the core QBO configuration:

``` xml
<?xml version="1.0"?>
<Routes>
  <CustomRoutes>
    <CustomRoute Name="Default-1-Queue" Url="api/{class}/queue/{operation}"/>
    <CustomRoute Name="Default-2-Parent" Url="api/{Object}/{ObjectID:int}/{class}/{operation}"/>
    <CustomRoute Name="Default-3-Singleton" Url="api/{class}/{operation}/{id:int}"/>
    <CustomRoute Name="Default-4-Default" Url="api/{class}/{id:int}"/>
    <CustomRoute Name="Default-5-Any" Url="api/{class}/{operation}"/>
  </CustomRoutes>
</Routes>
```

### Route Ordering

Route ordering is important; the `CustomRouteConfiguration` will order routes alphabetically. If you wish to add routes that are applied ahead of QBO's default routes, ensure your route name precedes the word 'Default' (e.g 'Custom-*'. If you wish your custom routes to be applied after QBO's default routes, ensure your route name succeed the word 'Default' (e.g. 'Post-*').

### Singleton operations

```
api/{class}/{operation}/{id}?{parameters}
```

This will invoke a method signature equivalent to `{class}/{operation}?ID={id}&{parameters}`

### Default routing

```
api/{class}/{operation}?{parameters}
```

This will invoke a method signature equivalent to `{class}/{operation}?{parameters}`.

### Aliasing

Aliases of QBO classes can be implement with custom routes, and include standard parameters. For example, the `Process` class might be used to manage Projects, using a custom route:

```
api/projects
```

## Deviations from strict RESTful conventions

### Patch

The standard POST operation (`/{class}/{id}`) will invoke QBO's `Save` method, which is equivalent of a RESTful `PATCH` instead of `POST`. This means that if a client POST omits a property from the target class, the property will remain unchanged, instead of NULLed. If the client intends to NULL a property, they should POST the property with no value.  For example:

```
// This will update a Contact's FirstName and LastName, but leave the MiddleName alone
/contact/1?FirstName=Jane&LastName=Doe

// This will update a Contact's FirstName, LastName, and NULL out the MiddleName
/contact/1?FirstName=Jane&MiddleName=&LastName=Doe

```

## Enable PUT and DELETE on IIS

IIS default settings do not provide for PUT and DELETE operations. [To enable](https://stackoverflow.com/questions/12440277/how-do-i-enable-http-put-and-delete-for-asp-net-mvc-in-iis), go to IIS Manager > Handler Mappings. Find `ExtensionlessUrlHandler-Integrated-4.0`, double click it. Click `Request Restrictions...` button and on `Verbs` tab, add both `DELETE` and `PUT`. 
