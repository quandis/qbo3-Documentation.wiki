## 2019 Jan 24

### JsonReader native support

QBO operations (methods, statements and services) may now return a `JsonReader`, in addition to the existing `DataSet`, `DataReader`, `XmlReader`, `Object`, `Collection` and `Void` return types.  Two uses cases for this include:

* IService plugins that pull JSON data from a remote source don't need to convert to an object or XML, and
* Statements that use SQL's [FOR JSON](https://docs.microsoft.com/en-us/sql/relational-databases/json/format-query-results-as-json-with-for-json-sql-server?view=sql-server-2017) clause

For example, the following SQL can return JSON data:

``` sql
SELECT Contact.FirstName, Contact.LastName 
FROM Contact 
WHERE ContactID=1
FOR JSON PATH, WITHOUT_ARRAY_WRAPPER
```

returns

``` json
{ 
  'Contact' : {
    'FisrtName': 'John',
    'LastName': 'Doe'
  }
}
```

Note that `HttpAsyncHandler` can convert a native `JsonReader` to `XML` or pass to an `XSLT` (by converting to `XML` first).

### Custom Route HttpMethod property

Custom routes now support `HttpMethods`, so they can be bound to one or more HTTP methods (`get`, `post`, `put`, `delete`, `patch`).

### SqlService [exception handling](https://github.com/quandis/qbo3-Documentation/wiki/Extension:-SqlService#exception-handling)

If a SQL query raises an exception, the `SqlService` can map the exception to a native .NET exception, leveraging `HttpAsyncHandler`'s translation of .NET error codes to RESTful HTTP responses.
