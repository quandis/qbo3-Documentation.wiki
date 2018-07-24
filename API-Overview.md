The QBO Application Programming Interface (API) is implemented as a REST-like interface. QBO's data tier comprises over 100 classes (tables), each of which has a matching REST endpoint ({.ashx handler). For example:

- `/Contact/Contact.ashx`: handler for all Contact-related API calls
- `/Message/Message.ashx`: handler for all Message-related API calls

Every class support a common set of RESTful operations. For example:

- `/Contact/Contact.ashx/Save`: persists contact information to the Contact table
- `/Message/Message.ashx/Select?ID=1`: returns a row from the Message table `WHERE MessageID=1`
- `/Process/Process.ashx/Search?DateOpened>=1/1/2018`: returns all Process rows `WHERE DateOpened >= '1/1/2018'`
- `/Attachment/Attachment.ashx/Delete?ID=2,3,4`: deletes Attachments `WHERE AttachmentID IN (2,3,4)`
- `/Score/Score.ashx/Dashboard?Dimensions=CreatedDate,ScoreTemplateID` renders a cube of the Score table based on the `CreatedDate` and `ScoreTemplateID` dimensions.

> Note: the Document module's primary table name is `Attachment`. Note that `Attachment/Delete` removes `Attachment` row(s) from the `Attachment` table, **and** deletes the corresponding file(s) from the imaging store.

Additionally, each module typically supports custom operations, such as:

* `/Contact/Contact.ashx/Geocode?{Parameters}`: geocodes a contact
* `/Message/Message.ashx/Send?{Parameters}`: sends an email
* `/Attachment/Attachment.ashx/Upload?{Parameters}`: uploads a document
* `/Score/Score.ashx/Calculate?{Parameters}`: executes a calculation
* `/Decision/Decision.ashx/Process?{Parameters}`: processes a workflow

## Method Signatures ##

A QBO **method signature** represents the combination of a class, an operation, and the parameters passed to the operation, usually written as:

`{ClassName}/{Operation}?{Parameters}`

Method signatures can be invoked in several ways, most typically via a web browser.

### Invoke via a browser ###

When accessing QBO via a web browser, you must construct a full URL to invoke a method signature, such as:

`https://acme.quandis.net/Contact/Contact.ashx/Search?LastName=Doe`

or, more abstractly:

`https://{BaseUrl}/{Module}/{ClassName}/{Operation}?{Parameters}`

**BaseURL**: the website running a QBO instance. Most clients will have a DEV, UAT and PROD environment, such as `devacme.quandis.net`, `uatacme.quandis.net`, and `acme.quandis.net`.

**Module**: QBO classes that are tightly related to each other share a common folder. For example, the Contact folder includes handler for the Contact, Organization, Collection, State, Court, and Geography classes.

**ClassName**: a QBO class (with a corresponding database table)

**Operation**: a method (C# method call), statement (SQL statement to execute), or service (third party web request) to execute.

**Parameters**: parameters to pass to the operation. For web requests, QBO normally supports passing parameters as [form urlencoded data](https://www.w3.org/TR/html401/interact/forms.html) via either GET or POST parameters.

### Invoke via XML ###

QBO's Import module supports processing QBO method signature via XML:

```
<ContactCollection>
  <!-- Save a new Contact -->
  <ContactItem>
    <FirstName>John</FirstName>
    <LastName>Doe</LastName>
  </ContactItem>
  <!-- Geocode the White House -->
  <ContactItem Method="Geocode">
    <Address>1600 Pennsylvania Ave</Address>
    <City>Washington</City>
    <State>DC</State>
  </ContactItem>
  <!-- Delete ContactID=6 -->
  <ContactItem> Method="Delete">
    <ID>6</ID>
  </ContactItem>
</ContactCollection>
```

### Invoke via Spreadsheet ###

The Import module's `BatchEngine` supports executing QBO method signatures by uploading a spreadsheet:

|ClassName|Operation|ToAddress|Subject|Template|
|---------|---------|---------|-------|--------|
|Message|Send|customer1@gmail.com|Thank you for your payment, Amy|Mortgage Payment Notice|
|Message|Send|customer2@outlook.com|Thank you for your payment, Bruce|Mortgage Payment Notice|

### Invoke via SQL ###

QBO's queuing infrastructure provides a special queue, implemented as a SQL table, to allow SQL statements to cause method signatures to be invoked.

```
-- Geocode contacts that are missing a latitude or longitude
INSERT INTO ObjectQueue (ClassName, Operation, Attributes, ObjectQueue, Queue, QueuedDate)
SELECT 'Contact', 'Geocode', 'ID=' + ContactID, 'Geocoding ' + Contact, 'DefaultQueue', GETDATE()
FROM Contact
WHERE Latitude IS NULL OR Longitude IS NULL

-- Launch a foreclosure process for all loans that are 90 days delinquent
INSERT INTO ObjectQueue (ClassName, Operation, Attributes, ObjectQueue, Queue, QueuedDate)
SELECT 'Foreclosure', 'Save', 'LoanID=' + LoanID, 'Foreclosure for ' + Loan, 'DefaultQueue', GETDATE()
FROM Loan 
WHERE DATEDIFF(DAYS, LastPaymentDate, GETDATE()) >= 90
```

> When dealing with SQL statements, new QBO developers often ask 'why queue a data operation like `Contact/Geocode` or `Foreclosure/Save` when SQL can just manipulate the data directly?'. 
> If all the method signature is doing is data manipulation, the queuing infrastructure does not add much value. Many QBO method signatures offer functionality that is in part implemented in the application tier, and cannot be replicated in SQL. 
> In the examples above, `Contact/Geocode` makes API calls to a mapping provider, and `Foreclosure/Save` may invoke a rule matrix to determine what workflow to launch for a given foreclosure.

## Authentication

To access QBO via automation, developers can leverage QBO's mixed authentication. This allows the developer's software to access QBO functionality without the need to explicitly call `Security/Login.ashx`. The mixed authentication works as follows:

* If there is an X-ApiKey HTTP header present, the server will authenticate against a SecurityAccess row
* If there is no User-Agent HTTP header, basic authentication will be used
* If there is an HTTP header matching any one of the headers specified in `qbo.Security.Properties.Settings.BasicAuthenticationHeaders`, basic authentication will be used
* If the HTTP User-Agent header contains any of the user agents strings specified in `qbo.Security.Properties.Settings.BasicAuthenticationUserAgents`, basic authentication will be used
* Otherwise, forms authentication will be used

By default, the configuration settings are set to:

* BasicAuthenticationHeaders: SOAPAction
* BasicAuthenticationUserAgents: Gecko/ /21.0

These may be extended via the UI from Design > Configuration > Modules > Person > Settings. Note that multiple headers and user agents may be specified with a semi-colon delimited list:

* BasicAuthenticationHeaders: SOAPAction;MyCustomHeader
* BasicAuthenticationUserAgents: Gecko/ /21.0;curl

### X-ApiKey authentication code sample

From Design > User Accounts > {User}, the Keys tab will allow administrators to create, activate and deactivate custom ApiKeys, and limit their access to specific IP addresses and date ranges. Once created, an ApiKey can be used from code:

```
public void LoginWithApiKey()
{
	// Perform a PersonSearch.
	var request = HttpWebRequest.Create("https://demo.quandis.net/Security/Person.ashx/Search?DisplaySize=5");
	request.Headers.Add("X-ApiKey", "mySampleApiKey");
	request.Method = "GET";
	using (var response = request.GetResponse())
	{
		// do something with the response
		// note the response will include Set-Cookie headers for ASP.NET_SessionID and qbo.Security
	}
}
```

### Basic authentication code sample

Basic authentication may be used as follows:

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Net;
using System.Text;
using System.Threading.Tasks;
using System.Web;

namespace qbo.Sample
{
	class Program
	{
		static void Main(string[] args)
		{
			string url = "https://demo.quandis.net/Contact/Organization.ashx/Save?Organization=Amce Tool Corp.";
			var request = WebRequest.Create(url);
			var cache = new CredentialCache();
			cache.Add(new Uri("https://demo.quandis.net"), "Basic", new NetworkCredential("myUser", "myPwd"));
			request.Credentials = cache;
			request.PreAuthenticate = true;
			using (WebResponse response = request.GetResponse())
			{
				// do something with the response, if you want
			}
			Console.WriteLine("\n\nPress enter to exit");
			Console.ReadLine();
		}
	}
}

```

## Fiddler is your friend ##

Developers who prefer learning with real-world example can use [Fiddler](https://www.telerik.com/fiddler) to inspect the API calls made as one navigates through the QBO user interface. In the image below, Fiddler is used to inspect what happens when saving a Message:

[[https://github.com/quandis/qbo3-Documentation/blob/master/images/Fiddler.MessageSave.png|Fiddler]]

## Saving data ##

When calling Each QBO class implements a `Save` endpoint, as well as `Insert` and `Update`.