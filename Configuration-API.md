QBO  can be extensively configured via the web browser. From Design > Configuration, the following pages are available:

* **Modules**: maintain module-specific dropdown lists, templates, statements, filters, services and application settings
* **Logging**: maintain logging sources and listeners
* [**Queuing**](https://github.com/quandis/qbo3-Documentation/wiki/queuing-api): maintain queues, monitor items being processed asynchronously
* [**File Objects**](https://github.com/quandis/qbo3-Documentation/wiki/Document-API#ifileobject-plugins): maintain locations to store files (FTPs sites, SAN folders, Amazon S3, client imaging systems)
* **Schedules**: maintain the Schedule table, leveraged by many other modules
* **Calendars**: maintain the Calendar and Holiday tables
* [**Packages**](#packages): install business-specific functionality with a single click
* [**Data Tuning**](#data-tuning): optimize QBO configuration to improve database performance

## Configuration Monitoring

QBO is designed to run on a server farm, and enables power users to alter configuration settings which, in some cases, need to be propagated to all servers in a server farm. Such propagation is accomplished via Configuration Monitoring. Specifically, a `ConfigurationMonitor` class does the following:

* scans the bin folder for DLLs that include a `ConfigurationMonitorAttribute` attribute (pointing to some method to run), and registers the monitoring method
* starts a timer
* each time it's timer elapses, executes each registered monitoring method

For websites, initiating configuration monitoring is done via the `Application_Start` method found in `Global.asax`.

As of this writing, there are three monitoring methods in the QBO standard deployment:

* **`ConfigurationEntry`**: enables overrides of any .config file based on the BaseConfiguration class
  * scans the ConfigurationEntry table for recent changes, and loads the configuration data into the application domain's memory
* **`SystemDefault`**: enables overrides of application settings
  * scans the SystemDefault table for application setting changes, and writes any application settings to web.config
* **`CachedFile`**: enables overrides of standard XSLTs
  * scans the ConfiguationEntry table for 'FileOverride' entries, and copies them from a configured FileObject (e.g. Amazon S3, Azure, etc.)

### Configuration Entry

Upon detecting a ConfigurationEntry table change, the ConfigurationEntry corresponding collection is updated to contain the ConfigurationXml value that was saved to the database. Consider the following example:

* A new statement called `SCRASelect` is added under the `Contact` module resulting in a record being added to `ConfigurationEntry`. The `ConfigurationEntry` record contains:
  * **Source** = Contact.config`
  * **ConfigurationType** = qbo.Application.Configuration.DbStatementCollection
  * **ConfigurationKey** = SCRASelect
  * **ConfigurationXml** = {Statement Xml}
  * **UpdatedDate** = {Date Added}
* The `ConfigurationMonitor` will detect the new record based on last poll date.
* `ConfiguraitonMonitor` will invoke the `Update` method. The `Update` method must be implement in each class that inherits from `BaseConfiguration`. In this case it will deserialize the ConfigurationXml which updates Contact statement collection and then wires the statement into the Contact configuration) 

### Targeting Specific Servers

In some case, including multi-tenant installations and code roll-outs, it is useful to have configuration entries that apply to some servers, but not others. This can be accomplished by using the `qbo.Application.Properties.Settings.ConfigurationFilter` application setting. For example:

```
<setting name="ConfigurationFilter" serializeAs="String">
  <value>PROD-2016-09-15</value>
</setting>
```

When a web.config file includes this setting, the server's ConfigurationEntry/Monitor method will include ConfigurationEntry rows where:

* ConfigurationEntry.Filter is NULL, or
* ConfigurationEntry.Filter = qbo.Application.Properties.Settings.ConfigurationFilter

For example, assume:

* you are deploying a new OCR plugin (`qbo.Attachment.GoogleDrive`) as part of a code deployment. 
* machines P1, P2, P3 and P4 contain your 'old' code base (without the OCR plugin)
* machines P5, P6, P7 and P8 contain your 'new' code base (with the OCR plugin)
* you intend to deploy a setup package (`Setup.OCR.xml`)
  * this includes an `IService` entry for `Attachment.config` so users can call `Attachment/OCR`

If you run the `Setup.OCR.xml` package as-is, all machines (P1..P8) will attempt to wire an `IService` entry to `qbo.Attachment.GoogleDrive.dll`. Machines P1..P4 don't have `qbo.Attachment.GoogleDrive.dll`, so they will encounter an error.

This error can be avoid as follows:

* In the `web.config` file for P5..P8, set the `ConfigurationFilter` to some value that is different than P1..P4 (e.g. `PROD-2016-09-15`)
* Edit `Setup.OCR.xml` manually, adding a Filter node to each `ConfigurationEntry`: `<Filter>PROD-2016-09-15</Filter>`
* Run the manually edited setup package against any server

This will create `ConfigurationEntry` rows that will only be read by servers P5..P8.  Servers P1..P4 will ignore those rows. It also means that servers P1..P4 will not be able to call any newly created `Attachment/OCR` method, but that's true prior to the code deployment anyway.

Once machines P1..P4 have been 'decommissioned', you should run the following SQL to ensure you keep `Attachment/OCR` available for future code deployments:

```
UPDATE ConfigurationEntry SET Filter = NULL WHERE Filter = 'PROD-2016-09-15'
```
## Packages

Packages are QBO 'add-ons' that provide pre-configured functionality in QBO. Package files are simply QBO-compliant XML files that contain data and configuration entries to rapidly set up functionality. For example, the **Compliance** package will install the data and configuration required to manage compliance audits for attorneys in the mortgage space.

To view packages available for install, navigate to Design > Configuration > Packages (`Import/ImportFile.ashx/PackageList`).

To install a packages, click on the name of the package.

### Creating packages

Developers can create packages by:

* Creating a theme (empty ASP.NET web project)
* Adding the required XSLTs, javascript, and css files to the project
* Creating an import-framework compliant XML documents, placed in `Config/Setup.{Package Name}.xml`
* Deploying the project to the target QBO system.

Note that custom configuration components (statements, filters, file objects, etc.) should be part of the package file, so they are stored in the `ConfigurationEntry` table instead of cluttering the core configuration files.

See Source: Theme.Compliance.csproj for an example package.

## Data Tuning

QBO attempts to assist with keeping the database highly tuned as follows:
* Data Retention Policy: control what data is audited, and schedule purges of data that is no longer needed
* Entity View: maintain how tables participate in the Entity view
* Index Tuning: maintain indexes, including removing unused indexes and creating indexes specific to a site's particular usage
* Extranet Tuning: analyze a site's usage, and auto-configure triggers and object configuration to optimize performance

### Data Retention Policy

All QBO tables have the option of being audited. Auditing comprises a history table to which changing data is copied, and a trigger that copies the data that is being changed. For example, the `Organization` table may have an `OrganizationHistory` trigger that copies data to an `OrganizationHistory` table. Every time an `Organization` row is updated or deleted, a copy of the row being updated or deleted (along with the user and time stamp of the change) is copied to the `OrganizationHistory` table. These history table can grow quite large quite rapidly, especially where there are 'portfolio updates' be passed into QBO on a daily basis.

The Data Retention Policy dashboard will display, for each installed module:

* Module: the name of the module (which is the same as the database table)
* History: reflects whether History information is being tracked
  * Not installed: there is no {Module}History table for the module
  * Not configured: there is a {Module}History table, but the trigger to populate it is disabled
  * Enabled: there is a {Module}History table, and a trigger to populate it is enabled
* Purge: reflects whether there is a schedule job to purge data from the table
  * Not scheduled: there is no job to purge data from the table
  * X months, Run {some schedule}: data older than X months will be purged according to {some schedule}
    * e.g. 120 months, Run every 1 day(s) @ 03:00:00am will delete data more than 10 years old daily at 3 am
* History purge: reflect whether there is a scheduled job to purge data from the history table
  * these parameters are the same as Purge, except they apply to the History table only

#### Data Tuning Best practices:

* Logging tables (E.g. `QueueLog`, `ImportLog`, `SecurityLog`)
  * should not have history installed 
  * should purge data after a reasonable auditing time frame (e.g. 3 months)
* Rarely changing tables that have little business impact (e.g. `MessageRecipient`, `HolidayInstance`)
  * should not have history installed
* High volume tables (E.g. `Decision`, `DecisionStep`, `Attachment`, `Message`)
  * should purge history data after a reasonable auditing time frame (e.g. 3 months)

### Entity and EntityParent Views

The `Entity` and `EntityParent` Views are used by QBO to establish the relationships between rows in the system. It is the key to the `Summary` statement, which is leveraged by all `Summary` pages, and most data-driven templates (`Decision`, `Attachment`, `Message`). As a result the performance of the `Entity` view is critical to the overall performance of a QBO system.

The `Entity` must contains all tables for which a `Summary` statement will be run, which is almost all tables.

The `EntityParent` should contain only table which have a parent object, and can include a record more than once. For example, the `Valuation` table may have 'two' parents: a `Property`, and the `Valuation.Object/ID`. The `EntityParent` may include both for the `Valuation`.

When a `Summary` statement is run, a recursive common table expression (CTE) is used to calculate the `ObjectTree`: a table representing all ancestors and descendants of a record. Each object's `Summary` statement may be configured with optional parameters, including:

* **Ancestors**: a space-delimited list of tables that should be considered as ancestors
* **Descendants**: a space-delimited list of tables that should be considered as descendants
* **AncestorDepth**: number of generations to calculate ancestors to (a generation is 1 pass through the recursive CTE querying the Entity view)
* **DescendantDepth**: number of generations to calculate descendants to (a generation is 1 pass through the recursive CTE querying the EntityParent view)

The `Summary` statement performance can be impacted significantly by growth in tables, usually tables that participate in the `EntityParent` view. For example, the `ImportFileQueue` and `ImportLog` tables may grow very quickly in systems that are importing external data. Thus, as time passes, what was a performant `Summary` statement may become slow. 

The Design > Configuration > Data Tuning > Entity View > Options > Optimize Summary command will automatically configure the `Summary` parameters for a given class based on data actually in the system. It scans the `Entity` and `EntityParent` views to determine which ancestor and descendant records actually exist for a given class, and sets the `Ancestors` and `Descendants` parameter to the results so that future calls to the `Summary` statement do not need to query tables that won't return rows anyway.

This `OptimizeSummary` statement is certainly helpful, but manual input by an experienced power user can contribute to even more tuning. For example, a given system may hang thousands of `Attachment` or `Ledger/LedgerItem` records off an `Organization`. Nominally these records should be part of `Organization/Summary`. However, they do not have to be present in the `Summary` output if they are not being used by the UI or templated configurations like workflows. A power user can manually 'tune' the `Organization/Summary` statement, removing `Attachment` or `Ledger`, with the understanding that future UI or templated configurations won't have `Attachment` or `Ledger` data output by the `Summary` statement.

### Index Tuning

The `ConfigurationEntry/IndexList` method signature provides a list of indexes recommended for a given system. Recommended indexes include:

* A clustered primary key index on a table's identity column
* A non-clustered index on each foreign key (assuming the foreign key contains, or will contain, non-null values)
* A non-clustered index on `ObjectID/Object` for tables that follow QBO's `GenericObject` pattern
* A non-clustered index on each `Dimension`, as defined by the C# configuration file (for dashboard statistics)
* A non-clustered conditional index on `UpdatedDate`, for calculation of deltas and use by the data listener pattern
* A non-clustered index on each `SmartSearch` term used by the table's configuration file

### Extranet Tuning

The `ObjectAccess/Analysis` method (and corresponding statement) will analyze current data, and recommend extranet configuration settings for a given class. Recommendations are defined as:

* **Recommended**: this means a foreign key includes non-null data, and there are `PersonAccess` records exist mapping users to these foreign key values
* **Maybe**: this means a foreign key includes non-null data, but there are no `PersonAccess` records mapping users to any of these foreign key values
* **Disable**: this means a foreign key does not include any non-null data, meaning there is no possibility of users being mapped to values based on this data

