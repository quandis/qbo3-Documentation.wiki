The Import module facilitates data transforming and loading into QBO tables. Use cases include:

* Monitoring an FTP site for files to import
* Users dragging and dropping spreadsheets, delimited or XML files onto a web page
* Accepting an inbound web request, transforming the data, and executing method signatures

The Import module comprises the following classes:

|Class|Description|
|-----|-----------|
|ImportFileTemplate|Define how to process a given data source, including what IImportEngine to use.|
|ImportFileMapping|Define translations between data source columns and QBO columns. This is a child of the ImportFileTemplate class.|
|ImportFile|Tracks a spreadsheet, XML or JSON file to be imported.|
|ImportFileQueue|Track an individual record from an ImportFile.|
|ImportLog|Logging data created during the processing of an ImportFile.|
|ServiceRequest|Logs the processing of inbound or outbound third-party API calls.|

## Import different data types

The Import module includes several classes to manage the importing of data, including:

- **Batch Engine**: processes spreadsheets (typically Excel or CSV), assuming each row comprises a method signature.
- **XmlEngine**: processes XML documents, assuming nodes match QBO class and properties match class properties.
- **SqlBulkEngine**: bulk copies spreadsheet data into SQL server, and (optionally) executes a post-import statement to transform and load the data into QBO tables.
- **TaskEngine**: creates a task template based on a spreadsheet's columns, and creates a task for each row in the spreadsheet.

### Batch Engine

The `BatchEngine` handles everyone's favorite method of data exchange: the spreadsheet. Any QBO method signature can be invoked using a spreadsheet, simply by defining the appropriate column names.
If you name the first two columns as `ClassName` and `Operation`, the remaining columns simply need to match the QBO class properties (column names).

**Example 1:** Create Contact records

|ClassName|Operation|FirstName|LastName|
|--|--|--|--|
|Contact|Save|Alice|Apple|
|Contact|Save|Bobby|Beamer|
|Contact|Save|Charlie|Crowder|

**Example 2:** Launch an underwriting workflow for loans 12345, 23456, and 34567:

|ClassName|Operation|Template|Loan|
|--|--|--|--|
|Decision|Save|Underwriting|12345|
|Decision|Save|Underwriting|23456|
|Decision|Save|Underwriting|34567|

**Example 3:** Create welcome documents for new employees:

|ClassName|Operation|Template|Object|ObjectID|
|--|--|--|--|--|
|Attachment|Generate|Welcome Letter|Person|33
|Attachment|Generate|Welcome Letter|Person|34
|Attachment|Generate|Welcome Letter|Person|35

> Generic QBO classes, including Contact, Decision and Attachment, can be a child of any other QBO object. The `Object` property defines the class that the generic object is a child of, 
and the `ObjectID` property defines the primary key (identity column) of the parent record.

The batch engine is processed in 2 steps:

- An `ImportFileQueue` record is created for each row in the spreadsheet, and
- Each row in the `ImportFileQueue` is processed by the Queuing module

This allows you to isolate failures on a row-by-row basis, as well as control the system resources allocated to processing this data.

Spreadsheets with non-QBO column names can be mapped to QBO column names. Assume we wish to save a spreadsheet like this:

|First|Middle|Last|Address|City|State|Zip|
|--|--|--|--|--|--|--|
|Danny||Davidson|123 Main St.|Anywhere|CA|90210|
|Eric|Edward|Ericson|234 Center St.|Anywhere|CA|90210|

A power user can create an `ImportFileTemplate` including the following:

- Name: `My Custom Contact Import`
- Import Engine: `BatchEngine`
- Parameters: `ClassName=Contact&Operation=Save`
- Add four `ImportFileMap` rows:
  - `First => FirstName`
  - `Middle => MiddleName`
  - `Last => LastName`
  - `Zip => PostalCode`

Once created, the following method signature will start watching an FTP site, and process matching spreadsheets against this template:

```
ImportFile/Watch?Template=My Custom Contact Import&FileObject=SomeClientFtpSite&Path=/outbound/*.xslx
```

### XmlEngine

The XmlEngine processes heterogeneous method signatures. For example:



## Batch Apply




## Extending the Import module

Import module functionality can be extended by creating new classes that implement the IImportEngine interface. 
For example, custom binary files creates by mainframe export routines could be processed by creating a C# class along these lines:

```
using qbo.Import;
namespace acme.Import.Engines
{
	public class MainframeEngine: AbstractEngine 
	{
        public override async Task<bool> ImportAsync(IDictionary<string, object> parameters)
		{
			// QBO handles the storing, reading, and writing of the binary file with GetImportStreamAsync() for you. 
			using (Stream importStream = await GetImportStreamAsync()) 
			{
				// add custom code here to process the mainframe binary file
			}
		}
	}

}
```

Once such a plugin is uploaded to a QBO server farm, make it available to power users by adding an ImportEngine configuration node:

```
<ConfigurationEntryCollection>
	<ConfigurationEntryItem>
		<ConfigurationEntry>ImportEngine/MainframeEngine</ConfigurationEntry>
		<Source>ImportEngine.config</Source>
		<ConfigurationType>qbo.Import.Configuration.ImportEngineCollection</ConfigurationType>
		<ConfigurationKey>MainframeEngine</ConfigurationKey>
		<ConfigurationXml>
			<ImportEngine Name="MainframeEngine" Type="acme.Import.Engines.MainframeEngine, acme.Import.Engines" />
		</ConfigurationXml>
	</ConfigurationEntryItem>
</ConfigurationEntryCollection>
```

Lastly, create a template (or multiple templates) to leverage this new `MainframeEngine`:

```
<ImportFileTemplateCollection>
	<ImportFileTemplateItem>
		<ImportFileTemplate>Mainframe Import</ImportFileTemplate>
		<ImportEngine>MainframeEngine</ImportEngine>
		<Async>True</Async>
		<Repeatable>One</Repeatable>
		<SubscriberID>acme.com-ImportFileTemplate-MainframeEngine</SubscriberID>
	</ImportFileTemplateItem>
</ImportFileTemplateCollection>
```
