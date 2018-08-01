The QBO API can be extended by power users or developers via:

* Statements: custom SQL queries,
* Services: method signatures mapped to plugins that implement the `IService` interface,
* Classes: create new, customized QBO classes (developer only, requires Visual Studio)

The QBO framework evaluates a method signature via a waterfall evaluation. Given a method signature call in the form:

```
{Class}/{Operation}?{Parameters}
```

* If a class has a C# method marked with a `DbMethodAttribute` matching the `Operation`, the C# method is called, 
* If a class has a `Service` matching the `Operation`, the `Service's` plugin is called
* If a class has a `Statement` matching the `Opeation`, the `Statement` is called

## Statements

To create a new statement-based method signature `Contact/MyCustomStatement` class:

```
POST /Application/ObjectConfgiruation.ashx/StatementEdit
Table=Contact
&Name=MyCustomStatement
&ReturnType=DataSet
&Query=SELECT TOP 10 * FROM Contact
```

Once this statement has been created, the following method signatures is valid:

```
GET /Contact/Contact.ashx/MyCustomStatement
GET /Contact/Contact.ashx/MyCustomStatement?Output=Xml
GET /Contact/Contact.ashx/MyCustomStatement?Output=Json
```

### SQL Patterns

Statement may leverage several patterns implements by the QBO `SqlPattern` class to 'shape' the SQL passed by the application to the database server. 

#### {Where.Basic}

The `{Where.Basic}` expression will match a method signature's `{Parameters}` to class properties, generating an appropriate `WHERE` clause:

```
Contact/Search?LastName=Patr%&ContactTemplateID=&Status=Valid&Status=Invalid
```

will generate this SQL:

```
SELECT * FROM Contact WHERE LastName LIKE 'Patr%' AND Status IN ('Valid', 'Invalid')
```

#### {Select.ForeignKey} and {From.ForeignKey}

Given the `Contact` table's foreign keys include `ParentContactID` (key to `Contact.ContactID`) and `ContactTemplateID` (key to `ContactTemplate.ContactTemplateID`), we often do the following:

```
SELECT
    Contact.ContactID, ...
    ParentContact.Contact AS ParentContact, ...
    ContactTemplate.ContactTemplate AS ContactTemplate, ...
FROM Contact
    LEFT OUTER JOIN Contact AS ParentContact WITH (NOLOCK) ...
    LEFT OUTER JOIN ContactTemplate AS ContactTemplate WITH (NOLOCK) ...
```

Abstractly, this pattern includes:

* From clause: left outer join to all FK tables, aliasing the table as the FK column name (without the 'ID')
* Select clause: include the FK table's "main column" aliased as the FK column name (without the 'ID')

You may construct a `Statement.Query` like this:

```
SELECT {Select.ForeignKey} FROM {From.ForeignKey}
```

and `SqlPattern` will replace `{Select.ForeignKey}` with the list of columns following the select pattern above, and `{From.ForeignKey}` with the `FROM` statement following the pattern above.

#### Parameter Substitution and Literals

A nice feature of the `SqlPattern` class is automatic creation of `IN` clauses for dimensions. For example, we may want to display all contacts in New England:

```
... WHERE State IN ('ME', 'MA', 'NH', 'VT', 'CT', 'RI') ...
```

This can be done over the wire with:

```
Contact/Search?State=ME,MA,NH,VT,CT,RI
```

However, there are use cases where we want similar string substitution but are not using dimensions. An example is leveraging SQL's `OPENROWSET()` function to read Excel files; it does not allow use of variables to identify a file path.

```
-- This is not valid TSQL
DECLARE @FileName nvarchar(50) = 'MyTestFile.xlsx'
SELECT * FROM OPENROWSET('Microsoft.ACE.OLEDB.12.0', 'Excel 12.0;Database=' + @FileName + ';HDR=Yes', 'SELECT * FROM [Sheet1$]') 
```

In such cases, we can use literal substitution with `{Param.{ParamName}}`.  For example:

```
SELECT * FROM OPENROWSET('Microsoft.ACE.OLEDB.12.0', 'Excel 12.0;Database={Param.FileName};HDR=Yes', 'SELECT * FROM [Sheet1$]')
```

> Note: do not allow direct user data entry of such parameters; users could enter data that may result in SQL injection.

#### Xml Columns

For tables containing XML columns (such as `ImportForm.XmlData`), the `{Where.Basic}` clause support search and order by using SQL XML expressions.

```
ImportForm.ashx/Search?ImportFormTemplateID=22&XmlData.MyCustomField=SomeValue&OrderBy=XmlData.AnotherCustomField
```

This would generate a SQL clause like this:

```
SELECT ...
FROM ImportForm WITH (NOLOCK)
 ...
WHERE 
 [ImportForm].[XmlData].value('(//MyCustomField)[1]', 'nvarchar(255)') IS NOT NULL 
 ...
ORDER BY 
 [ImportForm].XmlData.value('(//AnotherCustomField)[1]', 'nvarchar(255)') DESC
```

Note that the expression `XmlData.MyCustomField` translates to `//MyCustomField`.  You can specify a more precise XPath expression using a 'dot' notation:

```
Search?XmlData.ImportFormXml.MyGroup.MyCustomField=X generates ImportFormXml/MyGroup/MyCustomField
Search?XmlData...MyInnerNode.MyCustomField=X generates //MyInnerNode/MyCustomField
```

#### Class Inheritance

In designing these patterns, some tricky issues with inherited classes arose. For example, any Process-derived class (SkipTrace, Foreclosure, Bankruptcy, etc.) needs to address four issues:

* When inserting or updating, one must insert/update into the base table and derived table (e.g. `INSERT INTO Process` and `INSERT INTO SkipTrace`),
* One must ensure that the correct parameters are mapped into the correct table's insert or update statement,
* If there are no specified parameters for a table, the entire statement for the table must be omitted, and
* The where clause for a base table must be based upon primary keys for the derived table

##### DbStatement.Cascade 

In a configuration file, if a query is marked with Cascade="true", the SQL statement will be built from all non-abstract classes. For example, Abstract.config defines the basic structure of an Insert statement as:

```
INSERT INTO {Table} ({Select.Insert}) VALUES ({From.Insert}) SELECT SCOPE_IDENTITY() AS {Table}ID
```

For a non-derived class like Contact, this will produce:

```
INSERT INTO Contact (Contact, FirstName, LastName, ...) VALUES (@Contact, @FirstName, @LastName, ...) SELECT SCOPE_IDENTITY() AS ContactID
```

For a `Process`-derived class like `SkipTrace`, this will produce:

```
INSERT INTO Process (Process, ...) VALUES (@Process, ...) SELECT SCOPE_IDENTITY() AS ProcessID
INSERT INTO SkipTrace (SkipTrace, ..., ProcessID) VALUES (@SkipTrace, ..., SCOPE_IDENTITY()) SELECT SCOPE_IDENTITY() AS SkipTraceID
```

##### DbStatement.RequireParameters

An entire statement can be omitted from the formatted results by configuring the `DbStatement` with `RequireParameters=true`. For example:

```
/SkipTrace/Update?SubjectFound=1/1/2012&Status=Found&ID=18
```

will result in:

```
UPDATE Process SET Status=@Status WHERE ProcessID IN (SELECT ProcessID FROM SkipTrace WHERE SkipTraceID IN (18))
UPDATE SkipTrace SET SubjectFound=@SubjectFound WHERE SkipTraceID IN (18)
```

However, if there are no columns specified for the SkipTrace table:

```
/SkipTrace/Update?Status=Found&ID=18
```

will result in:

```
UPDATE Process SET Status=@Status WHERE ProcessID IN (SELECT ProcessID FROM SkipTrace WHERE SkipTraceID IN (18))
```

Likewise, if there are no columns specified for the Process table:

```
/SkipTrace/Update?SubjectFound=1/1/2012&ID=18
```

will result in:

```
UPDATE SkipTrace SET SubjectFound=@SubjectFound WHERE SkipTraceID IN (18)
```

### Filters

### Dimensions

### Search Terms

### Method Listeners


## Services


## Classes
