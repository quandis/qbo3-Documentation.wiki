QBO's `IService` interface is a hook for developers to integrate custom code into QBO. Key steps include:

- Create a CLR class that implements the `IService` interface's `InvokeAsync(IDictionary<string, object>)` method
- Deploy to server(s) running QBO
- Configure one or more Service endpoints to call your class

When implementing your class, consider whether to:

- Implement the `IService` interface directly, 
- Derive from `AbstractService`, which provides sugar for accessing QBO settings (like credentials), or
- Derive from `AbstractServiceRequest`, which adds logging information via QBO's `ServiceRequest` class

## Stock Quote example

The [AlphaVantage](https://github.com/quandis/qbo3-Documentation/blob/master/acme.Financial/src/server.Acme.Financial/AlphaVantage.cs) plugin obtains stock quotes from [AlphaVantage.co](https://www.alphavantage.co/). 

Starting out, we have:

```
namespace server.Acme.Financial
{
	public class AlphaVantage : AbstractService
	{
	}
}
```

Note that in our example, we derived from `AbstractService` instead of implementing `IService` directly; this allows use to leverage some sugar for accessing credentials and such.

Both the `AbstractService` and `IService` interface are defined in the `qbo3.Application` NUGET package, available from `https://nuget.quandis.net/nuget`.

To implement the `AbstractService`, we need to override the `InvokeAsync` method:

``` csharp
public override async Task<IServiceResult> InvokeAsync(IDictionary<string, object> parameters)
{
	var url = "https://www.alphavantage.co/query?apikey={myApiKey}&function=GLOBAL_QUOTE&symbol=MSFT";
	var result = new ServiceResult();
	var request = WebRequest.Create(url);
	using (var response = await request.GetResponseAsync())
	{
		using (var stream = response.GetResponseStream())
		{
			using (var reader = new StreamReader(stream))
			{
				var json = await reader.ReadToEndAsync();
				result.Success = true;
			}
		}
	}
	return result;
}
```

There are a few problems with this approach.

### Credentialing

The URL called for this web service should embed an ApiKey. Instead of baking into code, we'll choose to pull it from QBO configuration. The `AbstractService` base class provides a useful `CredentialCache` that enables the plugin to fetch credentials from QBO.

``` csharp
private string _ApiKey;
private string ApiKey
{
	get
	{
		if (_ApiKey == null)
		{
			var credential = CredentialCache.GetCredential(new Uri(ApiUrl), "Basic");
			_ApiKey = credential?.Password;
		}
		return _ApiKey;
	}
}
```

### Branching

The AlphaVantage service provides multiple functions: TIME_SERIES_INTRADAY, TIME_SERIES_DAILY, TIME_SERIES_WEEKLY, and TIME_SERIES_WEEKLY. Ideally, power users should be able to call something like this:

```
/Organization/StockIntraDay?Symbol=MSFT
/Organization/StockDaily?Symbol=MSFT
/Organization/StockWeekly?Symbol=MSFT
/Organization/StockQuote?Symbol=MSFT
```




## `IService` Inteface Properties

|Property|Description|
|-|-|
|ServiceConfig|A `qbo.Application.Configuration.Service` configuration section containing power user-configured properties.|
|Parent|A QBO `AbstractObject` from which the `IService` plugin is being invoked.|
