## Synchronous vs. Asynchronous methods

```
Unable to cast object of type 'System.Threading.Tasks.Task`1[System.Data.DataSet]' to type 'System.Data.DataSet'.
```

This occurs when a QBO `async` method name does not end with 'Async'; e.g.:

``` cSharp
[DbDataSetMethod]
public async Task<DataSet> MyMethod(IDictionary<string, object> parameters)
```

should be:

``` cSharp
[DbDataSetMethod]
public async Task<DataSet> MyMethodAsync(IDictionary<string, object> parameters)
```
